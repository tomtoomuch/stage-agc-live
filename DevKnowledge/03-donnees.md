# Modélisation et ingénierie des données

Le MLD v0.2 prévoit 56 tables logiques candidates. L'implémentation MongoDB embarque les détails des huit catégories dans knowledge_items : code, commandes, procédures, cours, corrections, ressources, bonnes pratiques, conformité. Les tags et technologies sont des catalogues distincts ; les associations embarquées favorisent l'atomicité. Les versions technologiques sont distinguées des références génériques.

PostgreSQL : dix tables métier RNCP documentées, migrations 001/002, API optionnelle désactivée par défaut. La création de preuve et son association sont transactionnelles en SQL ; le contrôle d'une connaissance MongoDB ne garantit pas une transaction inter-moteurs. Le risque de suppression concurrente nécessite une stratégie de réconciliation. SQLite conserve les métriques.

BC01 : modélisation, SQL et mise à disposition ; l'ETL multi-source et le RGPD restent à démontrer. Sources : [README.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/README.md) ; [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md) ; [backend/knowledge-service/app/rncp/migrations/001_certification.sql](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/backend/knowledge-service/app/rncp/migrations/001_certification.sql) (fichier inventorié).

[Retour à l'index](00-index.md)
