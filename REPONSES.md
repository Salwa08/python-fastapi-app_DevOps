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
