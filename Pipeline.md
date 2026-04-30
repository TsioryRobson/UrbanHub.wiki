
# Pipeline CI/CD ms6-validateur-capteur


Le pipeline GitHub Actions est défini dans `.github/workflows/ms6-validateur.yml`. Il se déclenche sur les modifications du microservice `ms6-validateur-capteur`, du `docker-compose.yml` ou du workflow lui-même.


## Déclencheurs du workflow

Le workflow est configuré avec la section `on` de `.github/workflows/ms6-validateur.yml`. Il ne s'execute pas sur toutes les modifications du monorepo : il combine des conditions de branche et des conditions de chemins.

### Push


Le workflow s'exécute lors d'un `push` uniquement si :

- la branche cible est `main` ou `develop` ;
- au moins un fichier modifie correspond a l'un des chemins surveillés :
  - `ms6-validateur-capteur/**` ;
  - `docker-compose.yml` ;
  - `.github/workflows/ms6-validateur.yml`.

Extrait du workflow :

```yaml
on:
  push:
    branches: [ main, develop ]
    paths:
      - "ms6-validateur-capteur/**"
      - "docker-compose.yml"
      - ".github/workflows/ms6-validateur.yml"
```


### Pull request

Le workflow s'exécute lors d'une `pull_request` uniquement si :

- la pull request cible la branche `main` ;
- au moins un fichier modifié correspond à l'un des chemins surveillés :
  - `ms6-validateur-capteur/**` ;
  - `docker-compose.yml` ;
  - `.github/workflows/ms6-validateur.yml`.

Extrait du workflow :

```yaml
on:
  pull_request:
    branches: [ main ]
    paths:
      - "ms6-validateur-capteur/**"
      - "docker-compose.yml"
      - ".github/workflows/ms6-validateur.yml"
```


### Conditions supplémentaires des jobs


Tous les jobs ne s'exécutent pas dans les mêmes cas :

| Job | Condition d'exécution |
| --- | --- |
| `test` | S'exécute dès que le workflow est déclenché. |
| `quality` | S'exécute après réussite du job `test`. |
| `build` | S'exécute après `quality`, uniquement pour un événement `push`. Il ne s'exécute pas sur une pull request. |
| `deploy-staging` | S'exécute après `build`, uniquement pour un `push` sur la branche `main`. |


Les jobs sont organisés en quatre étapes :

```text
test -> quality -> build -> deploy-staging
```

## 1. Job `test`


Objectif : vérifier rapidement que le code applicatif fonctionne.

Actions principales :

- checkout du monorepo ;
- installation de Python ;
- installation des dependances `requirements.txt` et `requirements-dev.txt` ;
- execution de `pytest tests`.

Commandes executees :

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt -r requirements-dev.txt
pytest tests
```


Ce job valide les routes FastAPI et la logique de classification des capteurs.

## 2. Job `quality`


Objectif : produire les rapports qualité et sécurité après les tests.

Actions principales :

- execution de pytest avec couverture ;
- generation de `coverage.xml` ;
- verification du seuil de couverture minimal de 80 % ;
- upload des rapports de tests et de couverture ;
- analyse SonarCloud ;
- analyse Snyk JSON ;
- export Snyk lisible avec l'etape `Export Snyk readable`.

Commandes executees :

Installation des dependances :

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt -r requirements-dev.txt
```

Execution de la couverture :

```bash
pytest tests \
  --junitxml=report_tests.xml \
  --cov=src \
  --cov-config=.coveragerc \
  --cov-branch \
  --cov-report=term-missing \
  --cov-report=xml:coverage.xml \
  --cov-fail-under=80
```

Export Snyk lisible :

```bash
mkdir -p 05_analyse_apres
snyk test --file=requirements.txt | tee 05_analyse_apres/snyk_apres.txt || true
```

## 3. Job `build`


Objectif : construire et vérifier l'image Docker du microservice.

Actions principales :

- authentification vers GitHub Container Registry ;
- build de l'image Docker ;
- tag avec le SHA Git et `latest` ;
- lancement temporaire du conteneur ;
- verification de `/health` sur le port 8000 ;
- publication de l'image vers GHCR.

Commandes executees :

Build de l'image Docker :

```bash
docker build \
  -t ${{ env.IMAGE_NAME }}:${{ github.sha }} \
  -t ${{ env.IMAGE_NAME }}:latest \
  ./${{ env.SERVICE_DIR }}
```

Verification du conteneur sur le port 8000 :

```bash
docker run -d --name ms6-validateur-test -p 8000:8000 ${{ env.IMAGE_NAME }}:${{ github.sha }}
for i in {1..20}; do
  if curl -fsS http://localhost:8000/health; then
    docker logs ms6-validateur-test
    docker rm -f ms6-validateur-test
    exit 0
  fi
  sleep 2
done
docker logs ms6-validateur-test
docker rm -f ms6-validateur-test
exit 1
```

Publication vers GHCR :

```bash
docker push ${{ env.IMAGE_NAME }}:${{ github.sha }}
docker push ${{ env.IMAGE_NAME }}:latest
```

Images produites :

```text
ghcr.io/tsioryrobson/urbanhub/ms6-validateur:${{ github.sha }}
ghcr.io/tsioryrobson/urbanhub/ms6-validateur:latest
```

## 4. Job `deploy-staging`


Objectif : réserver l'étape de déploiement vers l'environnement de staging.

Actuellement, le job contient un placeholder :

```bash
echo "Staging deployment step ready for ms6-validateur."
echo "Branch a real deployment command here (SSH, registry push, Kubernetes, etc.)."
```


Il est exécuté uniquement sur un push vers `main`, après réussite du job `build`.

## Variables et permissions


Variables globales :

- `PYTHON_VERSION`: `3.11`
- `SERVICE_DIR`: `ms6-validateur-capteur`
- `IMAGE_NAME`: `ghcr.io/tsioryrobson/urbanhub/ms6-validateur`


Secrets attendus :

- `SONAR_TOKEN`
- `SNYK_TOKEN`
- `GITHUB_TOKEN` fourni automatiquement par GitHub Actions
