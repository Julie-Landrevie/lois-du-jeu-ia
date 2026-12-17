# Assistant IA sur les Lois du Jeu — RAG et évaluation de la qualité des réponses

Un assistant de questions-réponses sur les **Lois du Jeu de football (IFAB, édition 2026/27)**, et surtout une **grille d'évaluation** pour mesurer si ses réponses sont fiables : exactitude, source citée, bonne source, capacité à dire « je ne sais pas ».

La question posée : **un modèle de langage répond-il mieux quand on lui fournit le texte officiel (RAG) que lorsqu'il répond de mémoire ?** Les Lois du Jeu sont un bon terrain de test : le texte fait foi, il change chaque année (les nouveautés 2026/27 ne sont pas forcément connues d'un modèle), et les erreurs se vérifient facilement.

## Ce que fait le projet

```
PDF officiel ──► 1. Préparation ──► extraits étiquetés par loi (data/extraits.jsonl)
                    + contrôle qualité (les 17 lois sont-elles présentes ?)
Question ──────► 2. Recherche BM25 ──► passages les plus pertinents (4 en v1, 6 en v2)
                 3. Génération ──► réponse du modèle, qui doit citer [Loi N]
40 questions ──► 4. Évaluation ──► chaque réponse sans document et avec RAG (v1, v2)
                 5. Rapport ──► indicateurs comparés (outputs/rapport.md, outputs/comparaison.md)
```

| Étape | Fichier | Choix |
|---|---|---|
| Préparation des données | `rag/ingestion.py` | Découpage par loi (repérage des 17 titres), extraits de ~180 mots avec chevauchement de 40 mots, page conservée ; contrôle qualité par loi |
| Recherche | `rag/recherche.py` | BM25 codé à la main (mots-clés pondérés par leur rareté) : simple, explicable, sans service externe |
| Génération | `rag/assistant.py` | Mêmes consignes dans les deux modes : citer [Loi N], 3 phrases maximum, phrase d'abstention imposée, ne rien inventer |
| Modèle | `rag/modele.py` | Mistral, OpenAI ou modèle local (Ollama), température 0 ; mode « simulé » pour tester sans clé |
| Évaluation | `rag/evaluation.py` | Juge automatique (second appel au modèle) + relecture humaine possible ligne par ligne |
| Rapport | `rag/rapport.py` | Indicateurs par mode, liste des erreurs, accord juge / humain |

## Les indicateurs

| Indicateur | Ce qu'il mesure |
|---|---|
| Réponses exactes / partielles / fausses | Fond de la réponse comparé à une réponse de référence rédigée à partir du livret |
| Refus de répondre à tort | L'assistant dit « je ne trouve pas » alors que la réponse est dans le livret |
| Réponses qui citent une loi / la bonne loi | Traçabilité : peut-on vérifier la réponse ? |
| Refus justifiés | Questions hors document (classement d'un championnat, futsal…) : l'assistant doit refuser plutôt qu'inventer |
| Rappel de la recherche | La bonne loi est-elle dans les passages fournis ? Sépare les erreurs de recherche des erreurs de génération |
| Accord juge / humain | Fiabilité du juge automatique, mesurée sur les réponses relues |

## Le jeu de questions

`data/questions.csv` : 40 questions, dont 36 dont la réponse est dans le livret (durée, joueurs, terrain, hors-jeu, fautes, coups francs, penalty, touche, corner, **trois nouveautés 2026/27**) et 4 hors document. Les réponses de référence ont été rédigées à partir des Lois du Jeu ; celles contestées pendant l'évaluation ont été vérifiées dans le livret (une corrigée, q30). Les autres n'ont pas encore été relues une à une : c'est la prochaine étape (voir Limites).

## Résultats (modèle `mistral-large-4`, température 0, 40 questions)

Les verdicts d'exactitude viennent d'un juge automatique, **puis d'une relecture humaine** des réponses notées fausses : chaque cas a été vérifié dans le livret officiel (colonne `verdict_humain` des fichiers de résultats). Tableau produit par `python3 main.py comparer`.

| Indicateur | Sans document | RAG v1 (5/11) | RAG v2 (6/11) |
|---|---|---|---|
| Réponses exactes | 75 % | 81 % | **94 %** |
| Réponses partielles | 0 % | 0 % | 3 % |
| **Réponses fausses** | **22 %** (8 sur 36) | **0 %** | **0 %** |
| Refus de répondre à tort | 3 % | 19 % | **3 %** |
| Réponses qui citent la bonne loi | 92 % | 78 % | **97 %** |
| Nouveautés 2026/27 bien traitées | 0 sur 3 | 3 sur 3 | 3 sur 3 |
| Refus justifiés (questions hors document) | 4 sur 4 | 4 sur 4 | 4 sur 4 |
| Bonne loi parmi les passages retrouvés | – | 83 % | **100 %** |
| Temps moyen par réponse | 8,6 s | 10,3 s | 8,8 s |

### 1. Sans le texte officiel, le modèle se trompe avec assurance

22 % de réponses fausses, souvent sur des règles récentes ou précises : 6 secondes au lieu de 8 pour le gardien, corner au lieu de coup de pied de but, carton jaune au lieu du décompte de 5 secondes sur une rentrée de touche (nouveauté 2026/27). Il cite pourtant une loi dans 97 % des cas : **une source citée ne garantit pas une réponse juste.**

### 2. Version 1 : aucune erreur, mais trop de refus

Avec le livret, l'assistant ne donne plus aucune réponse fausse, mais refuse à tort 19 % des questions. L'analyse des erreurs localise le maillon faible : **5 refus sur 7 viennent de la recherche** (la bonne loi n'était pas dans les passages fournis), pas du modèle. Cause identifiée : 40 % des extraits sont des pages hors des 17 lois (introduction, directives, protocole VAR) qui prennent la place des bons passages.

### 3. Version 2 : corriger la recherche suffit

Correctifs (`rag/versions.py`) : recherche limitée aux 17 lois (modifications 2026/27 comprises), 6 passages au lieu de 4, plus de citation « Loi 0 ». Mesuré d'abord sans appel au modèle (`tester-recherche`) :

| Périmètre | 4 passages | 6 passages | 8 passages |
|---|---|---|---|
| Tout le livret (v1) | 83 % | 94 % | 97 % |
| 17 lois seulement | 97 % | **100 %** (v2) | 100 % |

Résultat sur l'évaluation complète : refus à tort **19 % → 3 %**, réponses exactes **81 % → 94 %**, toujours aucune réponse fausse.

### 4. Le juge automatique ne suffit pas

Les trois réponses avec le livret notées « fausses » par le juge ont été relues dans le texte officiel : **aucune n'était fausse.** Pour la question du point de penalty (v1 et v2), le juge s'est trompé sur la façon dont la distance est mesurée ; pour la position du gardien sur un penalty, c'est **la réponse de référence qui était erronée** (elle oubliait « ou derrière sa ligne », Loi 14) et l'assistant citait correctement le livret. La référence a été corrigée dans `data/questions.csv`. Leçon pour tout assistant de ce type : un juge automatique permet de passer à l'échelle, mais les réponses qu'il conteste doivent être relues, et les références elles-mêmes vérifiées.

## Lancer le projet

```bash
pip install -r requirements.txt
cp .env.example .env            # puis renseigner le fournisseur, la clé et le modèle
# Télécharger le livret « Lois du Jeu 2026/27 (pages simples) » sur downloads.theifab.com
python3 main.py preparer --source data/lois_du_jeu_2026_27.pdf
python3 main.py demander "Combien de temps le gardien peut-il garder le ballon en main ?"
python3 main.py demander "Combien de temps le gardien peut-il garder le ballon en main ?" --mode sans_contexte
python3 main.py tester-recherche                         # rappel de la recherche par réglage, sans appel au modèle
python3 main.py evaluer --valides-seulement --version v1 # évaluation complète (sans document + RAG)
python3 main.py evaluer --valides-seulement --version v2 --modes rag
python3 main.py rapport                                  # recalcul après relecture humaine (colonne verdict_humain)
python3 main.py comparer                                 # sans document / RAG v1 / RAG v2
python3 -m unittest discover tests                       # 17 tests (livret fictif, modèle simulé)
```

Le PDF officiel n'est pas inclus dans ce dépôt (droits de l'IFAB) : chacun le télécharge sur le site officiel. Avec l'offre gratuite de Mistral, prévoir `DELAI_ENTRE_APPELS=6` à `8` dans `.env` (limite de 20 000 tokens par minute).

## Limites

- **40 questions** : assez pour comparer deux modes, trop peu pour des écarts fins entre modèles.
- **Juge automatique** : un modèle qui note un modèle peut se tromper (3 verdicts « faux » sur 3 démentis à la relecture) ; seules les réponses contestées ont été relues, les réponses jugées exactes ne l'ont pas toutes été.
- **Un seul modèle testé** (`mistral-large-4`) : les chiffres ne se transposent pas tels quels à un autre modèle.
- **Recherche lexicale** : BM25 rate les reformulations (« gardien » / « portier ») ; une recherche par embeddings serait l'étape suivante.
- **Découpage du PDF** : dépend de la mise en page ; le contrôle qualité signale une loi manquante ou trop courte.

## Pistes

Recherche hybride (BM25 + embeddings), comparaison de plusieurs modèles, questions piégées (règles d'anciennes éditions), suivi des indicateurs à chaque nouvelle édition des Lois du Jeu.
