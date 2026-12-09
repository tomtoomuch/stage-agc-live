# Catalogue des preuves

| ID | Référence | Portée |
|---|---|---|
| P01 | [Arbre dev](https://github.com/tomtoomuch/DevKnowledge/tree/429990d68d95477ff7c923d4c7c09ec797625b61) | Inventaire statique |
| P02 | [CI historique](https://github.com/tomtoomuch/DevKnowledge/actions/runs/43402738352) | a26ba97, six jobs rapportés |
| P03 | [CI 169](https://github.com/tomtoomuch/DevKnowledge/actions/runs/46285088930) | 9aa7ec0, convergence DOC-41 rapportée |
| P04 | [CI RNCP](https://github.com/tomtoomuch/DevKnowledge/actions/runs/42812756292) | 11 tests rapportés |
| P05 | [docs/iterations/doc-41-producer-convergence.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/doc-41-producer-convergence.md) | Rapport, interactions, incident D037 |
| P06 | [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md) | Contrat RNCP et limites |

Les liens CI proviennent des documents consultés ; journaux et artefacts non téléchargés dans cet audit. Le rapport annonce une expiration des artefacts le 13 décembre 2026 : conservation privée prioritaire, aucun dump ou secret dans ce dépôt public.

[Retour à l'index](00-index.md)


## V0.2 — sources supplémentaires

| ID | Source | Nature |
|---|---|---|
| P07 | [Routes CRUD](https://github.com/tomtoomuch/DevKnowledge/blob/337d0c00be1b3d20c1c0d2bfc46ca73da85ca1ee/backend/knowledge-service/app/api/routes/knowledges.py) | Code lu |
| P08 | [Repository](https://github.com/tomtoomuch/DevKnowledge/blob/337d0c00be1b3d20c1c0d2bfc46ca73da85ca1ee/backend/knowledge-service/app/repositories/knowledge_repository.py) | Code lu |
| P09 | [SQL 001](https://github.com/tomtoomuch/DevKnowledge/blob/337d0c00be1b3d20c1c0d2bfc46ca73da85ca1ee/backend/knowledge-service/app/rncp/migrations/001_certification.sql) | Code lu |
| P10 | [Gateway](https://github.com/tomtoomuch/DevKnowledge/blob/337d0c00be1b3d20c1c0d2bfc46ca73da85ca1ee/backend/api-gateway/src/app.js) | Code lu, extrait |
| P11 | [MCP server](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/mcp-service/devknowledge_mcp/server.py) | Code lu |
| P12 | [Rapport MCP/Ollama](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/docs/iterations/knowledge-mcp-foundation-2026-12-01.md) | Qualification historique rapportée |
| P13 | [Rapport RNCP multi-moteurs](https://github.com/tomtoomuch/DevKnowledge/blob/f17c153d11d9cc6080813054fccb07591fb84dcb/docs/iterations/rncp-stack-2026-11-24.md) | Qualification historique rapportée |

Aucune preuve de promotion déduite du seul nom de branche.


## V0.3 — preuves supplémentaires

P14 [Client Angular](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/frontend/ui-app/src/app/services/knowledge-api.service.ts) ; P15 [Archives](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/knowledge-service/app/repositories/knowledge_revisions.py) ; P16 [SQLite](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/supervisor/src/metrics-store.js) ; P17 [Sessions](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/supervisor/src/identity-sessions.js) ; P18 [JWT](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/supervisor/src/service-tokens.js) ; P19 [CI](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/.github/workflows/ci.yml). Code lu, extraits pour CI, sessions et SQLite. P03 et P04 : statut success vérifié via API GitHub, journaux non vérifiés.


## V0.4

P20 [PR 22](https://github.com/tomtoomuch/DevKnowledge/pull/22), fusion vérifiée ; P21 [promotion DOC-24](https://github.com/tomtoomuch/DevKnowledge/commit/429990d68d95477ff7c923d4c7c09ec797625b61), message et fichiers vérifiés ; P22 [comparaison des 23 branches](13-historique-git.md), API GitHub. Les résultats CI cités dans le message de promotion restent rapportés.


## V0.5

P23 [rapport latence](https://github.com/tomtoomuch/DevKnowledge/blob/c6f0bb4e003a121a7d5edc48b8569e00a96a020b/docs/iterations/doc-41-latency-qualification.md), résultats historiques partiels et limites. P24 [workflow latence](https://github.com/tomtoomuch/DevKnowledge/blob/c6f0bb4e003a121a7d5edc48b8569e00a96a020b/.github/workflows/readiness-latency.yml), présence dans diff Git, contenu non lu. P02/P03/P04 : 13 jobs success vérifiés par API jobs. Les comparaisons des cinq divergences figurent dans [historique](13-historique-git.md).
