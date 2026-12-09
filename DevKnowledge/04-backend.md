# Développements backend

Le KMS expose le CRUD des connaissances, les filtres combinables avant pagination, les favoris et les catalogues. Les GET individuels retournent un ETag ; PATCH/DELETE exigent If-Match, avec 428 si absent et 412 si périmé. Cela prévient l'écrasement silencieux d'une révision concurrente. Le Gateway centralise le routage et les contrôles d'accès. Les routes RNCP optionnelles permettent lecture du référentiel, consultation/création de preuves et liens connaissance-compétence. Le README indique une recherche regex littérale, non indexée plein texte.

BC01 : API REST ; BC03 : développement et sécurité. Sources : [README.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/README.md) ; [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md) ; fichiers inventoriés [backend/knowledge-service/app/api/routes/knowledges.py](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/backend/knowledge-service/app/api/routes/knowledges.py) et [backend/api-gateway/src/kms-proxy.js](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/backend/api-gateway/src/kms-proxy.js).

[Retour à l'index](00-index.md)
