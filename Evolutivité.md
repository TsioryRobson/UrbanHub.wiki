# Évolutivité et intégration UrbanHub

Ce document regroupe les éléments d'évolutivité du microservice `ms6-validateur-capteur` : ajout de capteurs, modification des seuils, intégration Docker Compose, intégration cloud/Kubernetes dans le cadre de BC04 et pistes d'amélioration.

## Positionnement dans UrbanHub

`ms6-validateur-capteur` intervient comme brique de validation des données capteurs. Il peut être appelé par un service de collecte IoT, un service d'analyse ou une passerelle API afin de transformer une mesure brute en décision exploitable.

Flux logique :

```text
Capteurs -> Collecte IoT -> ms6-validateur-capteur -> Analyse / Alerte / Journalisation
```

## Ajouter un nouveau capteur dans le validateur

L'ajout d'un capteur consiste à ajouter une nouvelle entrée dans la configuration des seuils, puis à vérifier que le validateur sait classer les mesures de ce capteur.

Procédure pas à pas :

1. Ouvrir `ms6-validateur-capteur/src/config.py`.
2. Ajouter le nom du capteur dans `SENSOR_THRESHOLDS`.
3. Définir un seuil `moderate`, un seuil `critical` et une `unit`.
4. Ajouter ou adapter les tests dans `tests/test_validator.py`.
5. Lancer les tests localement.
6. Vérifier l'endpoint `GET /thresholds`.
7. Tester l'endpoint `POST /validate` avec le nouveau capteur.
8. Mettre à jour la documentation si le capteur devient officiellement supporté.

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

Commandes de vérification :

```bash
pytest tests
curl http://localhost:8006/thresholds
curl -X POST http://localhost:8006/validate \
  -H "Content-Type: application/json" \
  -d '{"sensor":"ozone","value":130}'
```

## Ajouter ou modifier un seuil

Les seuils sont configurés dans `ms6-validateur-capteur/src/config.py`, dans la constante `SENSOR_THRESHOLDS`.

Chaque capteur utilise la structure suivante :

```python
SensorThreshold(moderate=<seuil_modere>, critical=<seuil_critique>, unit="<unite>")
```

Exemple de modification du seuil `pm25` :

```python
"pm25": SensorThreshold(moderate=20.0, critical=45.0, unit="ug/m3"),
```

Effet dans la logique de validation :

- si `value < moderate`, le niveau retourné est `normal` ;
- si `moderate <= value < critical`, le niveau retourné est `moderate` ;
- si `value >= critical`, le niveau retourné est `critical` et `valid` vaut `false`.

Après modification, il faut :

1. Adapter les tests qui vérifient les seuils attendus.
2. Lancer `pytest tests`.
3. Vérifier `GET /thresholds`.
4. Tester une mesure sous le seuil, au seuil modéré et au seuil critique.

## Intégration dans `docker-compose.yml` du groupe

Dans le `docker-compose.yml` du groupe, le service `ms6-validateur-capteur` est ajouté comme service applicatif indépendant.

Configuration cible :

```yaml
ms6-validateur-capteur:
  image: ghcr.io/mi202626/urbanhub/ms6-validateur:latest
  container_name: ms6-validateur-capteur
  ports:
    - "8006:8000"
  restart: unless-stopped
```

Note d'anonymisation : l'identifiant [`mi202626`](https://github.com/MI202626/UrbanHub) utilisé dans l'image [`ghcr.io/mi202626/urbanhub/ms6-validateur`](https://ghcr.io/mi202626/urbanhub/ms6-validateur) remplace mon nom personnel afin de respecter la consigne de ne pas mettre mon nom dans les devoirs.

Points importants :

- l'image est récupérée depuis GitHub Container Registry ;
- le port interne du conteneur reste `8000`, car Uvicorn démarre sur ce port dans le Dockerfile ;
- le port exposé sur la machine hôte est `8006`, afin d'identifier clairement le microservice ms6 ;
- aucun réseau explicite n'est déclaré dans le compose actuel : Docker Compose utilise donc le réseau par défaut du projet ;
- les autres services du compose peuvent appeler le validateur avec le nom de service `ms6-validateur-capteur` et le port interne `8000`.

URL depuis la machine hôte :

```text
http://localhost:8006/health
```

URL depuis un autre conteneur du même compose :

```text
http://ms6-validateur-capteur:8000/validate
```

## Lien avec BC04 : déploiement cloud

Dans le cadre de BC04, le microservice doit pouvoir s'intégrer dans une infrastructure cloud et être déployé de manière reproductible.

Intégration cible dans Kubernetes :

- le pipeline CI/CD construit l'image Docker ;
- l'image est publiée dans GHCR avec le tag du commit et le tag `latest` ;
- Kubernetes récupère cette image depuis le registre ;
- un `Deployment` lance les pods du validateur ;
- un `Service` expose le validateur à l'intérieur du cluster ;
- les microservices UrbanHub appellent le validateur via le DNS interne Kubernetes ;
- une sonde de vie utilise `GET /health`.

Ressources Kubernetes attendues :

| Ressource | Rôle |
| --- | --- |
| `Deployment` | Lance les pods du validateur, gère les réplicas et le rollout. |
| `Service` | Fournit une adresse stable interne au cluster. |
| `ConfigMap` | Peut porter une future configuration externe des seuils. |
| `Secret` | À utiliser si le service a besoin de tokens ou de credentials. |
| `Ingress` | Optionnel, uniquement si le validateur doit être exposé hors du cluster. |

Flux cible :

```text
ms-collecte-iot -> Service Kubernetes ms6-validateur-capteur -> ms-analyse
```

Conditions minimales avant une production cloud :

- image Docker construite et versionnée par SHA ;
- endpoint `/health` configuré comme readiness/liveness probe ;
- limites CPU/mémoire définies ;
- exposition réseau limitée aux services UrbanHub ;
- absence de vulnérabilité High non corrigée dans Snyk ;
- configuration des seuils externalisable à moyen terme.

## Pistes d'amélioration identifiées

### Améliorations fonctionnelles

- externaliser les seuils dans un fichier de configuration, une base de données ou une `ConfigMap` Kubernetes au lieu de les coder en dur dans `src/config.py` ;
- ajouter un endpoint d'administration sécurisé pour modifier les seuils sans redéployer ;
- ajouter un type ou une catégorie de capteur dans la réponse (`pollution`, `meteo`, `bruit`, etc.) ;
- produire directement un événement normalisé quand le niveau est `moderate` ou `critical` ;
- brancher le validateur sur un bus événementiel pour automatiser la création d'événements en aval.

### Améliorations techniques

- corriger les vulnérabilités Snyk restantes sur `starlette` avec une combinaison FastAPI/Starlette compatible ;
- ajouter une limite de taille de payload et des timeouts côté proxy ou API gateway ;
- ajouter des logs structurés pour faciliter le suivi des validations ;
- ajouter des métriques Prometheus : nombre de validations, capteurs inconnus, niveaux `critical` ;
- ajouter une configuration Kubernetes complète : `Deployment`, `Service`, ressources, probes et stratégie de rollout.

### Améliorations de tests

- ajouter des tests pour chaque capteur configuré ;
- tester les bornes exactes des seuils modérés et critiques ;
- tester explicitement la normalisation des noms de capteurs avec espaces et majuscules ;
- ajouter un test d'intégration Docker qui vérifie `/health` et `/validate` dans le conteneur.

## Recommandation d'architecture

Pour une intégration UrbanHub robuste :

- garder `ms6-validateur-capteur` stateless ;
- externaliser les seuils si les règles évoluent souvent ;
- publier les validations critiques dans un bus événementiel ;
- superviser le service avec `/health` ;
- versionner les images Docker par SHA ;
- bloquer la production sur les alertes Snyk High/Critical non corrigées.
