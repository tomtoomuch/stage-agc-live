# Architecture et décisions

Angular/Nginx → Gateway Express → KMS FastAPI ; MongoDB conserve les connaissances. Le Superviseur assure la collecte de métriques et, dans le candidat DOC-41, l'autorité d'identité. Le Gateway centralise l'accès externe, y compris les ressources statiques. Le cloisonnement réduit les chemins d'accès et rend explicites les responsabilités. PostgreSQL est la cible relationnelle, SQLite le stockage des métriques. ChromaDB/Ollama/MLflow relèvent de la cible IA décrite, non d'une qualification.

```mermaid
flowchart LR
 U[Utilisateur] --> G[Gateway]
 G --> F[Angular/Nginx]
 G --> K[KMS]
 G --> S[Superviseur]
 K --> M[(MongoDB)]
 S --> Q[(SQLite)]
 K -. option RNCP .-> P[(PostgreSQL)]
```

Schéma de synthèse documentaire, pas une capture du runtime. BC03 : conception technique.

Sources : [README.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/README.md) ; [docs/architecture/architecture-globale.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/architecture/architecture-globale.md)

[Retour à l'index](00-index.md)
