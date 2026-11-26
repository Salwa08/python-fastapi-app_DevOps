# TP 08 - Vérification des stratégies de matrice

Branche : [`feature/tp-strategies`](https://github.com/Salwa08/python-fastapi-app_DevOps/tree/feature/tp-strategies),
créée depuis `origin/main` au commit `ca8cd780844a122b5d01497d8c54875160c057df`.

## Exécutions vérifiées

Chaque run manuel a été lancé après le push du commit correspondant.
Son `headSha`, les résultats des jobs et les steps ont été vérifiés.

| Expérience | Commit exécuté | Réussis | Échoués | Annulés | Run |
| --- | --- | --- | --- | --- | --- |
| Matrice de base | `dbbfdb866df14a0a4e0e0f3419353711f0e8b120` | 6 | 0 | 0 | [45852692617](https://github.com/Salwa08/python-fastapi-app_DevOps/actions/runs/45852692617) |
| Échec contrôlé avec `fail-fast: true` | `5b7ea59176b9f75ef0f207ac09cc9f20c7362d02` | 4 | 1 | 1 | [45853644449](https://github.com/Salwa08/python-fastapi-app_DevOps/actions/runs/45853644449) |
| Échec contrôlé avec `fail-fast: false` | `2aed724b4ec4654a4338cb6fbd3989c52908574c` | 4 | 2 | 0 | [45854385465](https://github.com/Salwa08/python-fastapi-app_DevOps/actions/runs/45854385465) |
| Matrice finale avec `max-parallel: 2` | `6dc4fb4b5550bff6297da0f469e2615651260d1c` | 6 | 0 | 0 | [45854994747](https://github.com/Salwa08/python-fastapi-app_DevOps/actions/runs/45854994747) |

Les deux échecs de workflow intermédiaires sont intentionnels :
`tests/test_break.py` contient une assertion qui échoue sur Windows. Le
fichier est supprimé dans le commit final. Les différences entre les deux
expériences sont détaillées dans `REPONSES.md`.

## État final

- Ubuntu : Python 3.11, 3.12, 3.13 et 3.14 expérimental.
- Windows : Python 3.12 et 3.13 ; la combinaison Windows/3.11 est exclue.
- Les six jobs passent le linter et les 18 tests de l'API.
- Python 3.14 possède `experimental: true` et son échec éventuel est toléré.
- `fail-fast: false` permet de conserver tous les résultats.
- `max-parallel: 2` limite les exécutions simultanées.

Un suivi des états des jobs pendant le dernier run a observé deux jobs
en cours avec d'autres en attente. Aucun échantillon n'a dépassé deux jobs
en cours. Les résultats et les observations sont conservés dans
[`preuves/tp08-runs.json`](preuves/tp08-runs.json).

## Vérifications locales et dépôt

Le code de départ passe Ruff et les 18 tests localement avec une couverture
de 100 %. Le workflow passe `actionlint`. L'installation utilise les deux
fichiers de dépendances : les bibliothèques de l'application sont dans
`requirements.txt`, les outils de test dans `requirements-dev.txt`.

Le workflow est uniquement manuel. `main` a été rétablie comme branche par
défaut après les lancements et n'a pas été modifiée. Le commit de preuves
ne change pas le workflow exécuté et ne déclenche pas de run supplémentaire.

## Capture de l'onglet Actions

La capture demandée par l'énoncé reste à ajouter manuellement depuis
la [page du run final réussi](https://github.com/Salwa08/python-fastapi-app_DevOps/actions/runs/45854994747),
en faisant apparaître les six jobs de la matrice.
