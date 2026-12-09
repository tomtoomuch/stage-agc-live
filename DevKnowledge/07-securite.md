# Sécurité et conformité

Le candidat DOC-41 transfère l'identité au Superviseur : sessions opaques, RBAC, jetons internes vers KMS, comptes MongoDB distincts. La qualification historique documente le refus des comptes pending, la préservation des sessions indépendantes et la reprise après défaillance. L'API RNCP exige un mode authentifié et un garde réseau ; permissions provisoires knowledge.read/create. Les risques résiduels documentés comprennent HS256, rotation sans kid, TLS/mTLS et audit centralisé. Local-first ne suffit pas à démontrer le RGPD ; sauvegardes non chiffrées signalées.

BC01/BC03 : protection des données et sécurité. Sources : [docs/iterations/doc-41-producer-convergence.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/doc-41-producer-convergence.md) ; [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md) ; [docs/roadmap.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/roadmap.md).

[Retour à l'index](00-index.md)
