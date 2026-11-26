# TP 08 - Stratégies GitHub Actions

## Q1 - Matrice de base

Deux systèmes et trois versions de Python génèrent **6 jobs** :

| Système | Version Python |
| --- | --- |
| ubuntu-latest | 3.11 |
| ubuntu-latest | 3.12 |
| ubuntu-latest | 3.13 |
| windows-latest | 3.11 |
| windows-latest | 3.12 |
| windows-latest | 3.13 |

`runs-on` et l'input `python-version` de `setup-python` utilisent les valeurs
de `matrix`. Les versions sont des chaînes entre guillemets dans le YAML.

## Q2 - Matrice après exclude et include

La matrice contient toujours **6 jobs** : `6 - 1 + 1 = 6`.
`exclude` retire Windows/Python 3.11, puis `include` ajoute Ubuntu/Python 3.14.

| Système | Version Python | Expérimental |
| --- | --- | --- |
| ubuntu-latest | 3.11 | Non |
| ubuntu-latest | 3.12 | Non |
| ubuntu-latest | 3.13 | Non |
| ubuntu-latest | 3.14 | Oui |
| windows-latest | 3.12 | Non |
| windows-latest | 3.13 | Non |

`continue-on-error: ${{ matrix.experimental == true }}` autorise uniquement
l'échec du job ajouté avec `experimental: true`, sans faire échouer le workflow.

## Q3 - Tenter d'exclure Python 3.14

Ajouter Python 3.14 à `exclude` ne supprime pas le job créé par `include` :
les exclusions sont traitées avant les inclusions. Python 3.14 n'appartient
pas à la matrice de base et cette exclusion n'y correspond donc à aucun job ;
l'inclusion l'ajoute ensuite. Pour supprimer ce job supplémentaire, il faut
retirer ou modifier l'entrée correspondante de `include`.

Référence : [ordre de traitement de exclude et include](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idstrategymatrixexclude).

## Q4 - Comparaison de fail-fast true et false

Avec `fail-fast: true`, l'échec d'un job non expérimental provoque
l'annulation des autres jobs de la matrice encore en attente ou en cours.
Les jobs déjà terminés conservent leur résultat. Avec `false`, les autres
jobs continuent et on récupère leurs diagnostics ; le workflow échoue tout
de même si un job non autorisé à échouer échoue.

On choisit `true` pour obtenir un retour rapide et éviter du travail devenu
inutile après une erreur bloquante. On choisit `false` pour diagnostiquer
toutes les combinaisons de systèmes et de versions, notamment dans ce TP.
Un échec du seul job `experimental: true` reste toléré dans les deux cas
grâce à son `continue-on-error`.

Résultats observés sur les commits d'expérience :

| Réglage | Réussis | Échoués | Annulés | Run |
| --- | --- | --- | --- | --- |
| `fail-fast: true` | 4 | 1 | 1 | [45853644449](https://github.com/Salwa08/python-fastapi-app_DevOps/actions/runs/45853644449) |
| `fail-fast: false` | 4 | 2 | 0 | [45854385465](https://github.com/Salwa08/python-fastapi-app_DevOps/actions/runs/45854385465) |

Dans le premier run, Windows/Python 3.13 échoue et Windows/Python 3.12 est
annulé ; les quatre jobs Ubuntu sont déjà réussis. Dans le second, les deux
jobs Windows vont jusqu'à l'échec prévu et les quatre jobs Ubuntu réussissent.
Les deux workflows échouent volontairement à cause de cette assertion Windows.
Les commits exacts et les résultats sont détaillés dans `PREUVES.md`.
Le test temporaire `tests/test_break.py` est supprimé de la version finale.

## Q5 - Deux raisons d'utiliser max-parallel

1. Limiter la charge simultanée sur les runners, particulièrement sur une
   infrastructure autohébergée dont le processeur et la mémoire sont partagés.
2. Respecter la capacité des services utilisés par les tests : quotas d'API,
   connexions à une base de données ou nombre limité de licences d'outils.

Avec `max-parallel: 2`, les six jobs existent toujours, mais au maximum deux
s'exécutent simultanément. Le temps total peut augmenter ; le réglage ne
réduit pas le nombre de tests à effectuer.

Référence : [gestion des échecs et parallélisme d'une matrice](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations#handling-failures).
