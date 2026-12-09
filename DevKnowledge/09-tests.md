# Tests, qualité et incidents

Le rapport DOC-41 décrit CI 167 en échec (fixture D037 : collision de déclaration admin), correction par fixtureAdmin et assertions renforcées, puis CI 168/169 réussies. CI 169 : six jobs, douze interactions, Gateway 100 tests et 95,14 % de couverture lignes, Supervisor 60 tests, intégration identité 24 tests ; chiffres rapportés, non recalculés. Les scénarios incluent refus de démarrage, conservation de marqueurs, reprise opérateur, privilèges retirés/restaurés et offline. Latence DNS non injectée spécifiquement. La CI RNCP rapporte 11 tests PostgreSQL réels, références Mongo simulées.

BC03 : tests, surveillance et résolution documentée d'incident ; distinguer incident de recette et incident d'exploitation. Sources : [docs/iterations/doc-41-producer-convergence.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/doc-41-producer-convergence.md) ; [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md).

[Retour à l'index](00-index.md)
