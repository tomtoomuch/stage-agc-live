# Tests, qualité et incidents

Le rapport DOC-41 décrit CI 167 en échec (fixture D037 : collision de déclaration admin), correction par fixtureAdmin et assertions renforcées, puis CI 168/169 réussies. CI 169 : six jobs, douze interactions, Gateway 100 tests et 95,14 % de couverture lignes, Supervisor 60 tests, intégration identité 24 tests ; chiffres rapportés, non recalculés. Les scénarios incluent refus de démarrage, conservation de marqueurs, reprise opérateur, privilèges retirés/restaurés et offline. Latence DNS non injectée spécifiquement. La CI RNCP rapporte 11 tests PostgreSQL réels, références Mongo simulées.

BC03 : tests, surveillance et résolution documentée d'incident ; distinguer incident de recette et incident d'exploitation. Sources : [docs/iterations/doc-41-producer-convergence.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/doc-41-producer-convergence.md) ; [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md).

[Retour à l'index](00-index.md)


## V0.2 — nouvelles campagnes historiques

[Rapport MCP](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/docs/iterations/knowledge-mcp-foundation-2026-12-01.md) : 238 tests KMS (83 % couverture), 103 Gateway, 39 Angular, 3 MCP Windows et 3 Linux, 25 scripts ; recette stdio réelle rapportée, CI distante encore à exécuter selon le rapport. [Rapport RNCP](https://github.com/tomtoomuch/DevKnowledge/blob/f17c153d11d9cc6080813054fccb07591fb84dcb/docs/iterations/rncp-stack-2026-11-24.md) : 221 unitaires KMS, 11 POC, 18 groupes de contrôles sur chacune des deux recettes multi-moteurs. Correctifs : titre blanc 201 devenu 422, readiness PostgreSQL 503, décodage UTF-8 Windows. Course interbases toujours ouverte. Résultats rapportés, non indépendamment rejoués.


## V0.3 — vérification indépendante des statuts CI

API GitHub Actions consultée en lecture seule : [run 46285088930](https://github.com/tomtoomuch/DevKnowledge/actions/runs/46285088930) completed/success, HEAD 9aa7ec0bfa16af012a923c5b5b9d9778f3754446 ; [run 42812756292](https://github.com/tomtoomuch/DevKnowledge/actions/runs/42812756292) completed/success, HEAD d71e5d20483911881dabf227e8a776d27037f428. Statuts vérifiés indépendamment ; nombres de tests, journaux et artefacts non vérifiés par cette opération.


## V0.5 — qualification des délais et vérification des jobs

[Rapport latence](https://github.com/tomtoomuch/DevKnowledge/blob/c6f0bb4e003a121a7d5edc48b8569e00a96a020b/docs/iterations/doc-41-latency-qualification.md) : 27 scénarios prévus, niveaux N1 mocks DNS/Mongo, N2 HTTP, N3 injection réseau Docker. Seuils : 503 diagnostic <=4500 ms, reprise readiness <=10 s, healthy <=45 s, unhealthy <=65 s. CI #171 6/6 rapportée ; LATENCY #1 N1/N2 réussis, N3 nominal et offline échoués, LAT-A01 reprise à 2700 ms de délai unidirectionnel. RLT-05.1/2 : 90 essais chacun réussis selon rapport. R2 ajoute profils, compteurs et observations ; pas de résultat dynamique R2 attesté par ce document. DNS réel, opérations résiduelles et RBAC sous chaque profil restent NON_VERIFIED. Ne pas transformer une observation diagnostique de 60 s en seuil accepté de 10 s.

API jobs vérifiée : run 46285088930 six succès (docker, supervisor, frontend, gateway, KMS Linux/Windows) ; 42812756292 un succès rncp-postgres ; 43402738352 six succès mêmes catégories. Total 13/13 jobs sur trois runs, sans lecture des logs ni recalcul de couverture.
