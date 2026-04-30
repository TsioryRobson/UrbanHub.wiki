# Analyse SonarCloud High/Critical

## Objectif

SonarCloud est utilisé pour détecter les problèmes de maintenabilité, fiabilité et sécurité dans le code du microservice `ms6-validateur-capteur`.

Dans le pipeline, l'analyse est exécutée dans le job `quality`, après les tests et la génération du rapport de couverture.

## Configuration CI

Etape du workflow :

```yaml
- name: SonarCloud scan
  uses: SonarSource/sonarqube-scan-action@v7
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    SONAR_HOST_URL: https://sonarcloud.io
  with:
    projectBaseDir: ms6-validateur-capteur
```

La base projet est limitée à `ms6-validateur-capteur`, ce qui évite de mélanger l'analyse avec les autres microservices UrbanHub.

## Points contrôles

SonarCloud doit être surveillé en priorité sur les balises suivantes :

| Niveau | Signification | Action attendue |
| --- | --- | --- |
| Critical | Risque majeur de sécurité, bug bloquant ou défaut grave | Correction prioritaire avant livraison |
| High | Risque important pouvant impacter la production | Correction avant merge ou justification explicite |
| Medium | Risque modéré ou dette technique notable | Planifier la correction |
| Low | Amélioration mineure | Corriger si simple |

## Alertes SonarCloud identifiées

| Nom exact | Niveau SonarCloud | Localisation | Cause dans le code | Correction appliquée |
| --- | --- | --- | --- | --- |
| Do not perform equality checks with floating point values. | High | `ms6-validateur-capteur/tests/test_validator.py` | Comparaison directe de valeurs flottantes avec `==`. | Les assertions de seuil utilisent `pytest.approx(...)`. |
| Move this write permission from workflow level to job level. | Medium | `.github/workflows/ms6-validateur.yml` | Permission `security-events: write` définie au niveau global du workflow. | La permission d'écriture a été descendue dans le job `quality`, qui exécute les analyses. |
| The "python" image runs with "root" as the default user. Make sure it is safe here. | Medium | `ms6-validateur-capteur/Dockerfile` | L'image `python:3.11-slim` démarre par défaut avec l'utilisateur `root`. | Le Dockerfile crée `appuser`, ajuste les droits sur `/app`, puis exécute l'application avec `USER appuser`. |

## Signification des alertes SonarCloud

Les noms exacts correspondent aux règles SonarCloud déclenchées par le code analysé.

| Nom exact | Signification |
| --- | --- |
| Do not perform equality checks with floating point values. | Les nombres flottants peuvent produire de petites différences de précision en mémoire. Une comparaison directe avec `==` peut donc rendre un test fragile ou produire un résultat inattendu. Il vaut mieux comparer avec une tolérance, par exemple `pytest.approx(...)`. |
| Move this write permission from workflow level to job level. | Une permission d'écriture définie au niveau global du workflow est accordée à tous les jobs, même ceux qui n'en ont pas besoin. SonarCloud recommande de limiter cette permission au job concerné afin d'appliquer le principe du moindre privilège. |
| The "python" image runs with "root" as the default user. Make sure it is safe here. | Les images Docker Python démarrent par défaut avec l'utilisateur `root`. Si l'application est compromise, elle dispose alors de droits trop élevés dans le conteneur. La correction consiste à créer un utilisateur non privilégié et à lancer l'application avec `USER appuser`. |

## Analyse attendue pour ce microservice

Le code actuel est court et séparé en modules simples :

- `src/main.py` : creation de l'application FastAPI ;
- `src/routes.py` : exposition des endpoints ;
- `src/config.py` : seuils capteurs ;
- `src/schemas.py` : schemas Pydantic ;
- `src/validator.py` : logique metier.

Les zones les plus sensibles pour SonarCloud sont :

- la validation des entrées dans `SensorValidationRequest` ;
- la classification dans `classify_sensor_value` ;
- la gestion des capteurs inconnus ;
- la couverture des branches dans `src/validator.py`.

## Couverture disponible

Le rapport local `03_rapport_tests/rapport_tests.txt` indique :

```text
8 tests passed
Couverture totale: 85.71 %
Seuil requis: 80 %
```

Les modules `config.py`, `main.py` et `schemas.py` sont couverts à 100 %. Le module `validator.py` présente une couverture plus faible sur certaines fonctions d'affichage console, qui sont moins critiques que la logique API.

## Traitement des alertes High/Critical

Pour chaque alerte SonarCloud High ou Critical :

1. Identifier le fichier et la ligne signalés par SonarCloud.
2. Reproduire localement si l'alerte concerne un comportement.
3. Corriger le code ou justifier le faux positif.
4. Ajouter ou adapter un test.
5. Relancer :

```bash
cd ms6-validateur-capteur
pytest tests --cov=src --cov-config=.coveragerc --cov-branch --cov-report=term-missing
```

6. Relancer le pipeline GitHub Actions.

## Decision de livraison

Le microservice ne doit pas être considéré prêt pour staging si SonarCloud remonte une alerte `Critical` non traitée. Une alerte `High` doit être corrigée ou justifiée clairement dans la revue technique.
