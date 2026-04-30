# Guide de prise en main developpeur

Ce guide permet a un nouveau developpeur de recuperer le projet, installer les dependances, lancer les tests, executer le microservice localement et connaitre les secrets GitHub requis pour le pipeline CI/CD.

## Prerequis

- Python 3.11 ou 3.12.
- Docker.
- Git.
- Acces au depot GitHub `TsioryRobson/UrbanHub`.
- Optionnel : compte SonarCloud et Snyk pour reproduire les analyses CI.

## Cloner le depot et se positionner sur la bonne branche

```bash
git clone git@github.com:TsioryRobson/UrbanHub.git
cd UrbanHub
git fetch --all
git checkout feature/ms6-validateur-ec03
```

Pour travailler sur une evolution ou une correction :

```bash
git checkout -b feature/ms6-nom-de-la-modification
cd ms6-validateur-capteur
```

La branche `develop` sert de base de travail. La branche `main` est ciblee pour les pull requests de livraison.

## Installer les dependances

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

Pour generer le rapport complet avec couverture :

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

Resultat attendu d'apres le rapport existant :

```text
8 passed
Couverture totale superieure a 80 %
```

## Lancer le microservice localement

Depuis le dossier `ms6-validateur-capteur` :

```bash
uvicorn src.main:app --host 0.0.0.0 --port 8006
```

Verifier l'etat du service :

```bash
curl http://localhost:8006/health
```

Reponse attendue :

```json
{"status":"ok"}
```

Tester une validation capteur :

```bash
curl -X POST http://localhost:8006/validate \
  -H "Content-Type: application/json" \
  -d '{"sensor":"temperature","value":36.5}'
```

La reponse doit contenir :

```json
{
  "valid": true,
  "level": "moderate",
  "sensor": "temperature"
}
```

## Ajouter un nouveau capteur

L'ajout d'un capteur se fait dans `src/config.py`. Le validateur normalise le nom recu dans la requete, puis cherche ce nom dans `SENSOR_THRESHOLDS`.

Procedure pas a pas :

1. Ouvrir `ms6-validateur-capteur/src/config.py`.
2. Ajouter une entree dans le dictionnaire `SENSOR_THRESHOLDS`.
3. Definir le seuil modere, le seuil critique et l'unite.
4. Ajouter ou adapter un test dans `tests/test_validator.py`.
5. Lancer `pytest tests`.
6. Tester l'endpoint `/validate` avec le nouveau capteur.
7. Verifier que le nouveau capteur apparait dans `GET /thresholds`.

Exemple avec un capteur `ozone` :

```python
SENSOR_THRESHOLDS: dict[str, SensorThreshold] = {
    "c02": SensorThreshold(moderate=800.0, critical=1000.0, unit="ppm"),
    "temperature": SensorThreshold(moderate=35.0, critical=40.0, unit="degC"),
    "noise": SensorThreshold(moderate=70.0, critical=85.0, unit="dB"),
    "pm25": SensorThreshold(moderate=25.0, critical=50.0, unit="ug/m3"),
    "humidity": SensorThreshold(moderate=60.0, critical=80.0, unit="%"),
    "ozone": SensorThreshold(moderate=120.0, critical=180.0, unit="ug/m3"),
}
```

Test manuel :

```bash
curl -X POST http://localhost:8006/validate \
  -H "Content-Type: application/json" \
  -d '{"sensor":"ozone","value":130}'
```

Verifier aussi la configuration exposee :

```bash
curl http://localhost:8006/thresholds
```

## GitHub secrets requis

Ces secrets sont necessaires au workflow `.github/workflows/ms6-validateur.yml`.

| Secret | Role | Ou le configurer |
| --- | --- | --- |
| `SONAR_TOKEN` | Authentifie l'analyse SonarCloud executee dans le job `quality`. | GitHub repository > Settings > Secrets and variables > Actions > Repository secrets |
| `SNYK_TOKEN` | Authentifie l'analyse Snyk des dependances Python. | GitHub repository > Settings > Secrets and variables > Actions > Repository secrets |
| `GITHUB_TOKEN` | Token fourni automatiquement par GitHub Actions pour checkout, permissions CI et publication GHCR. | Automatique, aucune configuration manuelle requise |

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
    schemas.py    # schemas Pydantic
    validator.py  # logique metier
  tests/
    test_routes.py
    test_validator.py
  03_rapport_tests/
  04_analyse_avant/
  05_analyse_apres/
```

## Workflow de contribution

1. Creer une branche dediee depuis `develop`.
2. Modifier le code dans `ms6-validateur-capteur`.
3. Ajouter ou adapter les tests.
4. Lancer `pytest tests`.
5. Verifier la couverture.
6. Pousser la branche et ouvrir une pull request vers `main`.
7. Attendre la validation des jobs `test`, `quality`, `build`, `deploy-staging`.
