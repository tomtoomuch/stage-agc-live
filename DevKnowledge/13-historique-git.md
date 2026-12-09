# Historique Git et intégrations — V0.4

Baseline dev : [429990d](https://github.com/tomtoomuch/DevKnowledge/commit/429990d68d95477ff7c923d4c7c09ec797625b61). Comparaisons GitHub API par SHA, lecture seule. Les nombres sont relatifs à dev.

| Branche | Ahead | Behind | Statut |
|---|---:|---:|---|
| agent/doc-41-w1-identity | 0 | 23 | ancêtre |
| agent/doc-41-w2-resilience | 0 | 28 | ancêtre |
| chat | 0 | 1 | ancêtre |
| chat-knowledge-mcp-write | 1 | 1 | divergente |
| codex/doc-41-identity-migration | 0 | 5 | ancêtre |
| codex/knowledge-mcp-foundation | 1 | 1 | divergente |
| codex/rncp-full-stack-qualification | 1 | 38 | divergente |
| dev | 0 | 0 | identique |
| feature/issue-16-supervisor-gateway-contract | 0 | 75 | ancêtre |
| feature/issue-16-supervisor-mongo-runtime | 0 | 56 | ancêtre |
| feature/issue-16-supervisor-session-store | 7 | 50 | divergente |
| feature/issue-16-supervisor-users-manage | 0 | 51 | ancêtre |
| feature/knowledge-relations | 0 | 104 | ancêtre |
| feature/knowledge-tags | 0 | 150 | ancêtre |
| feature/knowledge-technologies | 0 | 142 | ancêtre |
| feature/poc-sqlserver-postgres-rncp | 0 | 119 | ancêtre |
| feature/postgres-rncp-foundation | 8 | 67 | divergente |
| feature/supervisor-identity | 0 | 98 | ancêtre |
| feature/supervisor-metrics-sqlite | 0 | 105 | ancêtre |
| feature/user-crud-volume-persistence | 0 | 111 | ancêtre |
| main | 0 | 230 | ancêtre |
| producer/doc-41-convergence | 0 | 9 | ancêtre |
| producer/doc-41-latency-qualification | 5 | 5 | divergente |

## Promotion et attribution

[PR 22](https://github.com/tomtoomuch/DevKnowledge/pull/22) fusionnée le 30 novembre 2026 à 08:08:50 UTC vers chat, merge 6ecc6fbee8630c86b3b714a5f62f317263ba3acb. Le commit dev 429990d indique promotion DOC-24, 41/41 contrôles locaux et CI #177 tentative 2, #178, RNCP #11 et POC #7 réussis ; résultats rapportés par le message, non vérifiés ici. La liste de fichiers du commit confirme l'ajout du Superviseur, RNCP, relations et opérations de sauvegarde. Main est historique, 230 commits derrière dev. Les deux branches MCP pointent au même SHA. Divergence ne signifie pas absence de portage équivalent.

Les 100 premiers commits retournés par l'API sur dev portent tous le compte auteur GitHub tomtoomuch. Cela établit une attribution Git, pas une preuve de rédaction humaine ni de contribution individuelle exclusive ; les rapports distinguent notamment Workers et Producer. Pour le dossier individuel, expliciter décisions, revues, corrections et démonstrations personnellement maîtrisées. Ne pas attribuer ce projet personnel au stage sans preuve.

[Retour à l'index](00-index.md)


## V0.5 — contenu des divergences

Comparaison GitHub depuis dev (diff calculé depuis ancêtre commun, non diff direct des arbres). MCP 41 fichiers : sources, archives, stdio, client, tests, corpus. RNCP qualification 18 : audit, readiness, restauration et course interbases. Fondation PostgreSQL 27 : migrations, API protégée, Compose optionnel ; fonctionnalités équivalentes présentes dans dev, identité exacte des fichiers non vérifiée. Sessions 5 : ancien chemin backend/collector, handlers privés non montés ; équivalent fonctionnel sous backend/supervisor dans dev. Latence 9 : workflow et banc dédié, pas de changement runtime annoncé. Les deux noms MCP désignent un seul commit.

[Rapport latence](https://github.com/tomtoomuch/DevKnowledge/blob/c6f0bb4e003a121a7d5edc48b8569e00a96a020b/docs/iterations/doc-41-latency-qualification.md) : candidat distinct, aucun merge autorisé selon le rapport.
