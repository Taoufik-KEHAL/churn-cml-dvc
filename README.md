# churn-cml-dvc

[![churn-dvc-cml](https://github.com/Taoufik-KEHAL/churn-cml-dvc/actions/workflows/ci.yml/badge.svg)](https://github.com/Taoufik-KEHAL/churn-cml-dvc/actions/workflows/ci.yml)

Pipeline MLOps de bout en bout pour prédire le départ des clients d'une banque (*churn*). Le code est versionné avec Git, les données et les modèles avec DVC, et chaque push ré-entraîne les modèles automatiquement.

## Fonctionnement:

À chaque push, GitHub Actions :

1. récupère les données et les modèles depuis Backblaze B2 (`dvc pull`) ;
2. ré-entraîne les trois modèles (`python script.py`) ;
3. versionne les nouveaux artefacts et les envoie vers B2 (`dvc add`, `dvc push`) ;
4. publie les fichiers `.dvc` mis à jour sur GitHub, s'ils ont changé ;
5. publie les métriques en commentaire avec CML.

| Élément | Où il est stocké |
|---|---|
| Code, workflow, fichiers `.dvc` | Git / GitHub |
| `data/` et `models/` | Backblaze B2 (API S3), via DVC |
| Clés d'accès B2 | Secrets GitHub et `.dvc/config.local` (non versionné) |

## Structure:

```
├── .dvc/config               # adresse du remote B2 (aucun secret)
├── .github/workflows/ci.yml  # pipeline CI/CD
├── data.dvc                  # empreinte du dataset
├── models.dvc                # empreinte des modèles
├── requirements.txt          # bibliothèques ML
└── script.py                 # entraînement et évaluation
```

## Résultats:

Random Forest (300 arbres, profondeur maximale 10), avec trois façons de traiter le déséquilibre des classes :

| Approche | F1 entraînement | F1 validation |
|---|---|---|
| Sans correction | 68,86 % | 57,45 % |
| Poids de classes | 78,61 % | **62,35 %** |
| SMOTE (`sampling_strategy=1.0`) | 90,98 % | 61,35 % |

