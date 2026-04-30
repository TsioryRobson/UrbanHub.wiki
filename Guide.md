# Guide de prise en main développeur

Ce guide permet à un nouveau développeur de récupérer le projet, d’installer les dépendances, de lancer les tests, d’exécuter le microservice localement et de connaître les secrets GitHub requis pour le pipeline CI/CD.

**Note d’anonymisation :** l’identifiant [`MI202626`](https://github.com/MI202626/UrbanHub) est utilisé à la place d’un nom personnel afin de respecter la consigne de ne pas inclure mon nom dans les devoirs, tout en permettant d’identifier le dépôt et les livrables.

## Prérequis

* Python 3.11 ou 3.12
* Docker
* Git
* Accès au dépôt GitHub `MI202626/UrbanHub`
* Optionnel : compte SonarCloud et Snyk pour reproduire les analyses CI

## Cloner le dépôt et se positionner sur la bonne branche

```bash
git clone git@github.com:MI202626/UrbanHub.git
cd UrbanHub
git fetch --all
git checkout feature/ms6-validateur-ec03
```

Pour travailler sur une évolution ou une correction :

```bash
git checkout -b feature/ms6-nom-de-la-modification
cd ms6-validateur-capteur
```

La branche `develop` sert de base de travail. La branche `main` est ciblée pour les pull requests de livraison.

## Installer les dépendances

Depuis le dossier `ms6-validateur-capteur` :

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt -r requirements-dev.txt
```

## Lancer les tests localement

```bash
pytest tests
```

Pour générer un rapport complet avec couverture :

```bash
pytest tests \
  --junitxml=03_rapport_tests/rapport_tests.xml \
  --cov=src \
  --cov-config=.coveragerc \
  --cov-branch \
  --cov-report=term-missing \
  --cov-report=xml:03_rapport_tests/coverage.xml \
  --cov-fail-under=80
```

**Résultat attendu d’après le rapport existant :**

```text
8 passed
Couverture totale supérieure à 80 %
```

## Lancer le microservice localement

Depuis le dossier `ms6-validateur-capteur` :

```bash
uvicorn src.main:app --host 0.0.0.0 --port 8006
```

Vérifier l’état du service :

```bash
curl http://localhost:8006/health
```

Réponse attendue :

```json
{"status":"ok"}
```

Tester une validation capteur :

```bash
curl -X POST http://localhost:8006/validate \
  -H "Content-Type: application/json" \
  -d '{"sensor":"temperature","value":36.5}'
```

La réponse doit contenir :

```json
{
  "valid": true,
  "level": "moderate",
  "sensor": "temperature"
}
```

## Ajouter un nouveau capteur

L’ajout d’un capteur se fait dans `src/config.py`. Le validateur normalise le nom reçu dans la requête, puis recherche ce nom dans `SENSOR_THRESHOLDS`.

**Procédure pas à pas :**

1. Ouvrir `ms6-validateur-capteur/src/config.py`
2. Ajouter une entrée dans le dictionnaire `SENSOR_THRESHOLDS`
3. Définir le seuil modéré, le seuil critique et l’unité
4. Ajouter ou adapter un test dans `tests/test_validator.py`
5. Lancer `pytest tests`
6. Tester l’endpoint `/validate` avec le nouveau capteur
7. Vérifier que le nouveau capteur apparaît dans `GET /thresholds`

**Exemple avec un capteur `ozone` :**

```python
SENSOR_THRESHOLDS: dict[str, SensorThreshold] = {
    "co2": SensorThreshold(moderate=800.0, critical=1000.0, unit="ppm"),
    "temperature": SensorThreshold(moderate=35.0, critical=40.0, unit="degC"),
    "noise": SensorThreshold(moderate=70.0, critical=85.0, unit="dB"),
    "pm25": SensorThreshold(moderate=25.0, critical=50.0, unit="ug/m3"),
    "humidity": SensorThreshold(moderate=60.0, critical=80.0, unit="%"),
    "ozone": SensorThreshold(moderate=120.0, critical=180.0, unit="ug/m3"),
}
```

## GitHub secrets requis

Ces secrets sont nécessaires au workflow `.github/workflows/ms6-validateur.yml`.

| Secret         | Rôle                                                                                                        | Où le configurer                                                                    |
| -------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `SONAR_TOKEN`  | Authentifie l’analyse SonarCloud exécutée dans le job `quality`                                             | GitHub repository > Settings > Secrets and variables > Actions > Repository secrets |
| `SNYK_TOKEN`   | Authentifie l’analyse Snyk des dépendances Python                                                           | GitHub repository > Settings > Secrets and variables > Actions > Repository secrets |
| `GITHUB_TOKEN` | Token fourni automatiquement par GitHub Actions pour le checkout, les permissions CI et la publication GHCR | Automatique                                                                         |

## Rejouer Snyk localement

```bash
cd ms6-validateur-capteur
snyk auth
snyk test --file=requirements.txt | tee 05_analyse_apres/snyk_apres.txt || true
```

## Structure utile

```text
ms6-validateur-capteur/
  src/
    main.py       # application FastAPI
    routes.py     # endpoints HTTP
    config.py     # seuils capteurs
    schemas.py    # schémas Pydantic
    validator.py  # logique métier
  tests/
    test_routes.py
    test_validator.py
  03_rapport_tests/
  04_analyse_avant/
  05_analyse_apres/
```

## Workflow de contribution

1. Créer une branche dédiée depuis `develop`
2. Modifier le code dans `ms6-validateur-capteur`
3. Ajouter ou adapter les tests
4. Lancer `pytest tests`
5. Vérifier la couverture
6. Pousser la branche et ouvrir une pull request vers `main`
7. Attendre la validation des jobs `test`, `quality`, `build`, `deploy-staging`
