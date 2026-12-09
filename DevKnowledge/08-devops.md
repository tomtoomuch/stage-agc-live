# DevOps, CI/CD et exploitation

L'arbre contient Dockerfiles, Compose standard et overlays GPU, recovery, RNCP ; workflows CI, RNCP PostgreSQL et POC stockage. Le README rapporte six jobs réussis pour a26ba97, incluant frontend, Gateway, Superviseur, KMS Windows/Linux et Docker. L'exécution hors ligne est qualifiée après préparation des images, pas le build entièrement offline. Les sauvegardes et reprises sont documentées ; le verrouillage des dépendances frontend/Superviseur reste à traiter selon la roadmap. CI ne vaut pas déploiement automatique attesté.

BC03 : automatisation des tests, livraison et exploitation ; BC02 MLOps non démontré. Sources : [README.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/README.md) ; [docs/roadmap.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/roadmap.md) ; fichiers inventoriés [.github/workflows/ci.yml](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/.github/workflows/ci.yml) et [compose.yaml](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/compose.yaml).

[Retour à l'index](00-index.md)


## V0.3 — workflow lu

[CI](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/.github/workflows/ci.yml) : push chat/dev/main, pull_request et workflow_dispatch ; contents: read ; annulation des exécutions concurrentes du même ref. Matrices MCP et KMS Windows/Linux, Python 3.14 et pip --require-hashes, Gateway npm ci Node 26, Angular Node 22 npm install (lockfile non validé), Supervisor Node 26 npm test. Actions épinglées à des SHA. Docker Ubuntu 22.04 pour compatibilité noyau MongoDB 8.0, validation Compose avec fixtures, vérification Dockerfiles, MongoDB jetable, pannes/reprise et rejeu offline. Rapports couverture/JUnit, rétention 14 jours pour artefacts Gateway/KMS. Workflow lu partiellement ; ne pas assimiler définition et exécution.
