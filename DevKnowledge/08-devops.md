# DevOps, CI/CD et exploitation

L'arbre contient Dockerfiles, Compose standard et overlays GPU, recovery, RNCP ; workflows CI, RNCP PostgreSQL et POC stockage. Le README rapporte six jobs réussis pour a26ba97, incluant frontend, Gateway, Superviseur, KMS Windows/Linux et Docker. L'exécution hors ligne est qualifiée après préparation des images, pas le build entièrement offline. Les sauvegardes et reprises sont documentées ; le verrouillage des dépendances frontend/Superviseur reste à traiter selon la roadmap. CI ne vaut pas déploiement automatique attesté.

BC03 : automatisation des tests, livraison et exploitation ; BC02 MLOps non démontré. Sources : [README.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/README.md) ; [docs/roadmap.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/roadmap.md) ; fichiers inventoriés [.github/workflows/ci.yml](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/.github/workflows/ci.yml) et [compose.yaml](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/compose.yaml).

[Retour à l'index](00-index.md)
