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
