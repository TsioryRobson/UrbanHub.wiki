# Analyse cybersécurité Snyk

## Objectif

Snyk analyse les dépendances Python du microservice `ms6-validateur-capteur` afin de détecter les vulnérabilités connues dans les paquets installés via `requirements.txt`.

L'analyse est exécutée dans le job `quality` du pipeline CI/CD.

## Configuration CI

Deux sorties sont produites :

- un rapport JSON pour l'archivage CI ;
- un rapport lisible dans `05_analyse_apres/snyk_apres.txt`.

Étapes du workflow :

```yaml
- name: Snyk dependency report
  uses: snyk/actions/python@master
  continue-on-error: true
  env:
    SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
  with:
    command: test
    args: --file=ms6-validateur-capteur/requirements.txt --json-file-output=ms6-validateur-capteur/snyk-report.json

- name: Export Snyk readable
  run: |
    mkdir -p 05_analyse_apres
    snyk test --file=requirements.txt | tee 05_analyse_apres/snyk_apres.txt || true
```

Le `|| true` permet de conserver le rapport même si Snyk détecte une vulnérabilité. Cela évite de perdre les détails de l'analyse dans les logs.

## Résultat observé après correction

Le fichier `05_analyse_apres/snyk_apres.txt` indique :

```text
Tested 11 dependencies for known issues, found 2 issues, 2 vulnerable paths.
```

Les vulnérabilités restantes concernent `starlette@0.41.3`, introduit par `fastapi@0.115.6`.

## Rappel synthétique des vulnérabilités CVE

Les vulnérabilités restantes sont référencées ci-dessous avec leur CVE, leur gravité et la dépendance concernée.

| CVE / identifiant Snyk | Nom | Gravité | Dépendance concernée | Chemin d'introduction |
| --- | --- | --- | --- | --- |
| `CVE-2024-27983` / `SNYK-PYTHON-STARLETTE-10874054` | Allocation of Resources Without Limits or Throttling | Medium | `starlette@0.41.3` | `fastapi@0.115.6 > starlette@0.41.3` |
| `CVE-2024-9506` / `SNYK-PYTHON-STARLETTE-13733964` | Regular Expression Denial of Service (ReDoS) | High | `starlette@0.41.3` | `fastapi@0.115.6 > starlette@0.41.3` |

Snyk recommande de passer `starlette` à `0.49.1`.

## Justification détaillée des corrections appliquées

Les rapports `04_analyse_avant/snyk_avant.txt` et `05_analyse_apres/snyk_apres.txt` indiquent tous les deux :

```text
Tested 11 dependencies for known issues, found 2 issues, 2 vulnerable paths.
```

Cela signifie qu'aucune correction de dépendance n'a encore supprimé les vulnérabilités Snyk. Les corrections appliquées à ce stade concernent principalement la mise en place et la traçabilité de l'analyse de sécurité.

| Correction appliquée | Justification |
| --- | --- |
| Ajout d'une analyse Snyk dans le job `quality` du pipeline CI/CD. | Cette étape permet de détecter automatiquement les vulnérabilités des dépendances Python à chaque modification du microservice, du workflow ou du `docker-compose.yml`. |
| Génération d'un rapport JSON `snyk-report.json`. | Ce rapport permet d'archiver un résultat exploitable par la CI et par les outils automatisés. |
| Génération d'un rapport lisible dans `05_analyse_apres/snyk_apres.txt`. | Ce fichier conserve une preuve claire des vulnérabilités détectées, lisible dans le dépôt et utilisable dans le dossier de livraison. |
| Utilisation de `continue-on-error: true` et `|| true` pour Snyk. | Cette configuration permet au pipeline de produire et de conserver les rapports même lorsque Snyk détecte une faille. Sans cela, le job pourrait s'arrêter avant l'archivage des informations utiles. |

Ces corrections améliorent la visibilité et le suivi de la sécurité, mais elles ne corrigent pas encore la cause technique : la version vulnérable de `starlette`.

## Justification des vulnérabilités non corrigées

Les deux vulnérabilités restent non corrigées car elles proviennent de `starlette@0.41.3`, une dépendance transitive installée via `fastapi@0.115.6`.

| Vulnérabilité non corrigée | Justification du maintien temporaire |
| --- | --- |
| `CVE-2024-27983` / `SNYK-PYTHON-STARLETTE-10874054` - Allocation of Resources Without Limits or Throttling | La correction recommandée impose de passer `starlette` à `0.49.1`. Une tentative de correction a été testée, mais la combinaison de versions avec `fastapi@0.115.6` provoque un échec du pipeline lors de l'installation des dépendances ou du build. De plus, le conteneur Docker ne fonctionne plus correctement après cette mise à jour. La vulnérabilité est donc maintenue temporairement, le temps d'identifier une combinaison FastAPI/Starlette compatible et stable. |
| `CVE-2024-9506` / `SNYK-PYTHON-STARLETTE-13733964` - Regular Expression Denial of Service (ReDoS) | Cette faille est plus critique, car elle est classée en gravité High. La correction par mise à jour de `starlette` a été essayée, mais elle casse la chaîne CI/CD et empêche le bon fonctionnement du conteneur Docker. Elle ne doit donc être acceptée que temporairement en démonstration ou en staging, avec une exposition limitée, jusqu'à la validation d'une mise à jour compatible de FastAPI et Starlette. |

La correction technique attendue est la suivante :

1. Identifier une version de FastAPI compatible avec une version corrigée de Starlette.
2. Tester la combinaison de versions dans un environnement local.
3. Vérifier que l'installation des dépendances, le build Docker et le démarrage du conteneur fonctionnent.
4. Relancer les tests unitaires.
5. Relancer Snyk et vérifier que le rapport ne contient plus ces deux vulnérabilités.

## Analyse du risque

Le risque principal est lié à l'exposition HTTP du service FastAPI :

- une faiblesse dans la gestion des ressources peut faciliter une saturation du service ;
- une faille ReDoS peut provoquer une consommation CPU excessive si un endpoint traite une entrée déclenchant un comportement regex vulnérable ;
- même si le microservice est simple, il est exposé via une API et doit être considéré comme un composant critique de la chaîne UrbanHub.

Mesures de réduction du risque :

- ne pas exposer directement le service sur Internet ;
- limiter l'accès au réseau interne UrbanHub ;
- appliquer un reverse proxy avec une limite de taille de requête et des timeouts ;
- surveiller la consommation CPU/mémoire du conteneur ;
- prioriser la mise à jour de `starlette`.

## Plan de correction

Actions recommandées :

1. Tester une version de FastAPI compatible avec une version corrigée de Starlette.
2. Éviter un pin direct de `starlette==0.49.1` tant que la compatibilité avec `fastapi@0.115.6` n'est pas validée.
3. Vérifier que l'installation des dépendances passe dans le pipeline.
4. Vérifier que le build Docker réussit et que le conteneur démarre correctement.
5. Relancer les tests unitaires et API.
6. Relancer Snyk.
7. Archiver le nouveau rapport dans `05_analyse_apres/snyk_apres.txt`.

Commandes locales :

```bash
cd ms6-validateur-capteur
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
pytest tests
snyk test --file=requirements.txt | tee 05_analyse_apres/snyk_apres.txt || true
```

## Décision de livraison

En l'état du rapport `05_analyse_apres/snyk_apres.txt`, le microservice n'est pas déployable en production, car une vulnérabilité `High` reste ouverte sur `starlette@0.41.3`.

Décision :

| Environnement | Décision | Justification |
| --- | --- | --- |
| Développement local | Acceptable temporairement | Le service est utilisé dans un cadre contrôlé pour développer et tester. |
| Démonstration / staging | Acceptable sous conditions | Possible uniquement si l'exposition est limitée, documentée et suivie, avec un plan de correction court. |
| Production | Non déployable en l'état | La vulnérabilité High ReDoS doit être corrigée avant toute exposition en production. |

La sécurité globale du microservice est donc partiellement maîtrisée grâce au pipeline Snyk, aux rapports archivés et au suivi des vulnérabilités. Elle n'est pas suffisante pour une mise en production tant que la dépendance vulnérable `starlette@0.41.3` n'est pas mise à jour ou remplacée par une version corrigée.
