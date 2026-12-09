# Modélisation et ingénierie des données

Le MLD v0.2 prévoit 56 tables logiques candidates. L'implémentation MongoDB embarque les détails des huit catégories dans knowledge_items : code, commandes, procédures, cours, corrections, ressources, bonnes pratiques, conformité. Les tags et technologies sont des catalogues distincts ; les associations embarquées favorisent l'atomicité. Les versions technologiques sont distinguées des références génériques.

PostgreSQL : dix tables métier RNCP documentées, migrations 001/002, API optionnelle désactivée par défaut. La création de preuve et son association sont transactionnelles en SQL ; le contrôle d'une connaissance MongoDB ne garantit pas une transaction inter-moteurs. Le risque de suppression concurrente nécessite une stratégie de réconciliation. SQLite conserve les métriques.

BC01 : modélisation, SQL et mise à disposition ; l'ETL multi-source et le RGPD restent à démontrer. Sources : [README.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/README.md) ; [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md) ; [backend/knowledge-service/app/rncp/migrations/001_certification.sql](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/backend/knowledge-service/app/rncp/migrations/001_certification.sql) (fichier inventorié).

[Retour à l'index](00-index.md)


## V0.2 — preuves dans le code

[Repository MongoDB](https://github.com/tomtoomuch/DevKnowledge/blob/337d0c00be1b3d20c1c0d2bfc46ca73da85ca1ee/backend/knowledge-service/app/repositories/knowledge_repository.py) : `_encode` transforme les UUID en chaînes, `_decode` restaure UUID et dates UTC ; `ensure_indexes` crée l'index deleted_at/created_at/_id. `list` applique re.escape(q), regex insensible à la casse sur titre, description, contenu, puis tri et pagination. Le comptage et la lecture sont deux opérations, donc pas une photographie transactionnelle garantie.

[Migration SQL 001](https://github.com/tomtoomuch/DevKnowledge/blob/337d0c00be1b3d20c1c0d2bfc46ca73da85ca1ee/backend/knowledge-service/app/rncp/migrations/001_certification.sql) : certification_frameworks, certification_framework_versions, certification_blocks, certification_competencies, assessment_criteria, evidence_types, evidence_artifacts, competency_evidence, knowledge_competency_links, competency_assessments. PK UUID, FK internes, unicité des codes dans leur parent, contrôle de dates et confidence_score entre 0 et 1. Les UUID MongoDB restent des références externes sans FK SQL.

[Recette RNCP](https://github.com/tomtoomuch/DevKnowledge/blob/f17c153d11d9cc6080813054fccb07591fb84dcb/docs/iterations/rncp-stack-2026-11-24.md) : course interbases reproduite, audit par lots de 500, maximum 100 identifiants invalides, sorties 0 cohérent/2 invalide/1 indisponible. Aucune réparation automatique. Preuve candidate BC01 de diagnostic de qualité et cohérence, non d'un ETL complet.


## V0.3 — historique et métriques

[Archives](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/knowledge-service/app/repositories/knowledge_revisions.py) : validation KnowledgeRead, export JSON, tri des clés, séparateurs compacts, UTF-8 et SHA-256. Clé archive knowledge_id:revision. Une collision est acceptée uniquement si empreinte et snapshot identiques ; sinon PyMongoError. Archivage de la pré-image avant CAS : un CAS perdant peut laisser une archive de la version courante, jamais d'une nouvelle version non validée. Ce choix évite une transaction intercollections pour ce contrat précis.

[SQLite](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/supervisor/src/metrics-store.js) : trois tables STRICT (metric_samples, service_metrics, gpu_metrics), FK avec cascade, index temporel, WAL, synchronous FULL, requêtes préparées et BEGIN IMMEDIATE. Validation de structure, bornes de 32 services et 16 GPU, JSON brut limité à 65536 unités UTF-16 (raw.length), pas à 65536 octets. Preuves BC01 de stockage structuré et validation.
