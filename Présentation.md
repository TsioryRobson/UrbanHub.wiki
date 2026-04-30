
# Présentation du microservice ms6-validateur-capteur


## Rôle dans UrbanHub


`ms6-validateur-capteur` est un microservice FastAPI chargé de valider et classifier les données issues des capteurs urbains. Il reçoit une mesure, identifie le type de capteur, compare la valeur aux seuils configurés, puis retourne un niveau de criticité exploitable par les autres briques UrbanHub.


Le service est volontairement simple et spécialisé : il ne stocke pas les données et ne gère pas l'orchestration globale. Sa responsabilité principale est de transformer une mesure brute en décision métier fiable.


Dans l'architecture UrbanHub, il joue le rôle de pont métier entre les données collectées et les traitements d'événements. Il évite que les services aval aient à connaître les seuils de pollution ou les règles de classification : ils reçoivent déjà une information normalisée, horodatée et catégorisée.


## Positionnement dans la chaîne UrbanHub


Le microservice s’insère dans la chaîne suivante :

```text

Collecte IoT -> Validateur de données capteur -> Traitement d'événement
```

| Étape | Rôle | Microservice concerné |
| --- | --- | --- |
| Collecte | Récupérer les mesures brutes produites par les capteurs urbains. | `ms-collecte-iot` |
| Validation | Normaliser le nom du capteur, vérifier qu'il est connu, comparer la valeur aux seuils et retourner un niveau de criticité. | `ms6-validateur-capteur` |
| Traitement d'événement | Exploiter les dépassements ou anomalies pour déclencher les traitements métier : analyse, journalisation, alerte ou incident. | `ms-analyse`, `ms-journalisation`, `ms-alerte-usager` |


Le validateur ne publie pas directement un message dans RabbitMQ dans l’état actuel du code. Il expose une API HTTP (`POST /validate`) qui permet à un service de collecte ou d’analyse de demander la qualification d’une mesure avant de créer un événement.


## Lien avec les exigences BC01


Le microservice contribue aux exigences du bloc BC01 liées à l’environnement, aux événements et aux incidents.

| Exigence | Attendu | Contribution de `ms6-validateur-capteur` |
| --- | --- | --- |
| `EX-ENV-02` | Des seuils de pollution doivent être configurables. | Les seuils par type de capteur sont centralisés dans `src/config.py` via `SENSOR_THRESHOLDS`. Ils peuvent être modifiés sans changer la logique de validation. L’endpoint `GET /thresholds` expose la configuration active. |
| `EX-ENV-03` | Les dépassements doivent générer des événements. | Le service détecte les dépassements en classant les mesures en `moderate` ou `critical`. Ce résultat permet aux services aval de générer un événement lorsqu’un seuil est atteint ou dépassé. |
| `EX-INC-02` | Les incidents doivent être horodatés et catégorisés. | Chaque réponse contient un `timestamp` UTC et un niveau `level` (`normal`, `moderate`, `critical` ou `unknown`). Ces informations servent de base à la catégorisation et à l’horodatage d’un incident. |

## Technologies

| Usage | Technologie | Version / précision |
| --- | --- | --- |
| Langage | Python | 3.11 dans l’image Docker `python:3.11-slim` |
| Framework API | FastAPI | `0.115.6` |
| Serveur ASGI | Uvicorn | `0.34.0` avec extras `standard` |
| Validation de données | Pydantic | `2.10.4` |
| Tests | Pytest | `8.3.4` |
| Couverture de tests | pytest-cov | `6.0.0` |
| Client de test HTTP | HTTPX | `0.28.1` |
| Conteneurisation | Docker | Image applicative basée sur `python:3.11-slim` |
| Orchestration locale | Docker Compose | Service exposé sur le port `8000` dans `docker-compose.yml` |
| Qualité et sécurité | GitHub Actions, SonarCloud, Snyk | Pipeline CI/CD et contrôles automatisés |

## Endpoints

| Méthode | Route | Description |
| --- | --- | --- |
| `GET` | `/health` | Vérifie que le service répond. |
| `GET` | `/thresholds` | Retourne les seuils configurés par capteur. |
| `POST` | `/validate` | Classe une mesure capteur selon les seuils. |


## Prérequis et lancement local


### Prérequis


Pour exécuter le service localement sans Docker :


- Python 3.11.
- `pip`.
- Un environnement virtuel Python recommandé.


Pour exécuter le service avec Docker :


- Docker.
- Docker Compose si l’on souhaite lancer la stack UrbanHub depuis `docker-compose.yml`.


### Lancement sans Docker


Depuis le dossier `ms6-validateur-capteur` :

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn src.main:app --host 0.0.0.0 --port 8006
```


Le service est alors accessible sur :

```text
http://localhost:8006
```


### Lancement avec Docker Compose


Depuis la racine du projet UrbanHub :

```bash
docker compose up -d ms6-validateur-capteur
```


Dans la stack Docker Compose, le service est exposé sur :

```text
http://localhost:8000
```


### Tests locaux


Depuis le dossier `ms6-validateur-capteur` :

```bash
pip install -r requirements.txt -r requirements-dev.txt
pytest
```


## Exemple de validation


Requête :

```json
{
  "sensor": "c02",
  "value": 500.0
}
```


Réponse attendue :

```json
{
  "valid": true,
  "level": "normal",
  "sensor": "c02",
  "threshold": 800.0,
  "timestamp": "2026-04-27T05:30:00.000000+00:00",
  "message": null
}
```


## Règles de classification

| Cas | Niveau retourné | `valid` |
| --- | --- | --- |
| Valeur inférieure au seuil modéré | `normal` | `true` |
| Valeur supérieure ou égale au seuil modéré et inférieure au seuil critique | `moderate` | `true` |
| Valeur supérieure ou égale au seuil critique | `critical` | `false` |
| Capteur inconnu | `unknown` | `false` |


## Seuils configurés

| Capteur | Seuil modéré | Seuil critique | Unité |
| --- | ---: | ---: | --- |
| `c02` | 800.0 | 1000.0 | ppm |
| `temperature` | 35.0 | 40.0 | °C |
| `noise` | 70.0 | 85.0 | dB |
| `pm25` | 25.0 | 50.0 | µg/m³ |
| `humidity` | 60.0 | 80.0 | % |
