# Tests, qualité et incidents

Le rapport DOC-41 décrit CI 167 en échec (fixture D037 : collision de déclaration admin), correction par fixtureAdmin et assertions renforcées, puis CI 168/169 réussies. CI 169 : six jobs, douze interactions, Gateway 100 tests et 95,14 % de couverture lignes, Supervisor 60 tests, intégration identité 24 tests ; chiffres rapportés, non recalculés. Les scénarios incluent refus de démarrage, conservation de marqueurs, reprise opérateur, privilèges retirés/restaurés et offline. Latence DNS non injectée spécifiquement. La CI RNCP rapporte 11 tests PostgreSQL réels, références Mongo simulées.

BC03 : tests, surveillance et résolution documentée d'incident ; distinguer incident de recette et incident d'exploitation. Sources : [docs/iterations/doc-41-producer-convergence.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/doc-41-producer-convergence.md) ; [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md).

[Retour à l'index](00-index.md)


## V0.2 — nouvelles campagnes historiques

[Rapport MCP](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/docs/iterations/knowledge-mcp-foundation-2026-12-01.md) : 238 tests KMS (83 % couverture), 103 Gateway, 39 Angular, 3 MCP Windows et 3 Linux, 25 scripts ; recette stdio réelle rapportée, CI distante encore à exécuter selon le rapport. [Rapport RNCP](https://github.com/tomtoomuch/DevKnowledge/blob/f17c153d11d9cc6080813054fccb07591fb84dcb/docs/iterations/rncp-stack-2026-11-24.md) : 221 unitaires KMS, 11 POC, 18 groupes de contrôles sur chacune des deux recettes multi-moteurs. Correctifs : titre blanc 201 devenu 422, readiness PostgreSQL 503, décodage UTF-8 Windows. Course interbases toujours ouverte. Résultats rapportés, non indépendamment rejoués.


## V0.3 — vérification indépendante des statuts CI

API GitHub Actions consultée en lecture seule : [run 46285088930](https://github.com/tomtoomuch/DevKnowledge/actions/runs/46285088930) completed/success, HEAD 9aa7ec0bfa16af012a923c5b5b9d9778f3754446 ; [run 42812756292](https://github.com/tomtoomuch/DevKnowledge/actions/runs/42812756292) completed/success, HEAD d71e5d20483911881dabf227e8a776d27037f428. Statuts vérifiés indépendamment ; nombres de tests, journaux et artefacts non vérifiés par cette opération.
