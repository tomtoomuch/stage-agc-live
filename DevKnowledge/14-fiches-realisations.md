# Fiches de réalisations techniques — préparation du rapport individuel

Ces fiches décrivent des réalisations du projet, non des affirmations de contribution personnelle. Compléter pour chacune : rôle exact, décisions prises, code personnellement maîtrisé, revue et démonstration.

## R01 — Persistance multi-moteurs (BC01 C4/C5)
Besoin : séparer connaissances, certification et métriques. Solution : MongoDB, PostgreSQL optionnel, SQLite du Superviseur. Les contraintes SQL garantissent l'intégrité interne ; les références interbases nécessitent un audit distinct. Résultat : migrations et API présentes dans dev ; qualification de restauration sur candidat RNCP. Limite : course interbases. Preuves P09/P13/P16/P21. [Données](03-donnees.md).

## R02 — CRUD concurrent (BC03 C4, BC01 C5)
Besoin : éviter l'écrasement de modifications. Solution : ETag, If-Match, CAS MongoDB et incrément de révision. Expliquer 428, 412, 400 et 204 ; distinguer atomicité d'une mutation et transaction interbases. Preuves P07/P08/P14. [Backend](04-backend.md).

## R03 — Identité et sécurité (BC03 C2/C4)
Besoin : autorité d'identité unique. Solution : migration vers Superviseur, scrypt compatible, sessions opaques hachées, RBAC et JWT interne court. Résultat : PR22 fusionnée et dev promu. Limites : HS256 transitoire, conformité non attestée. P05/P17/P18/P20/P21. [Sécurité](07-securite.md).

## R04 — Industrialisation et résilience (BC03 C5/C6/C7/C8)
Besoin : détecter les régressions et pannes. Solution : CI Windows/Linux, Docker, métriques SQLite, qualification des délais. Trois runs, 13 jobs réussis vérifiés ; qualification latence N3 incomplète. Expliquer D037 et LAT-A01 sans confondre défaut corrigé et incident ouvert. P02/P03/P04/P16/P19/P23. [Tests](09-tests.md).

## R05 — MCP et expérimentation IA (BC02 C2/C3 partiels)
Besoin : accès contrôlé au corpus depuis un assistant. Solution : trois outils stdio en lecture seule, Gateway, sources et révisions. Résultat candidat : 22/24 recherches conformes ; 0/18 réponses finales Ollama exploitables. Aucun modèle qualifié, pas de RAG démontré. P11/P12/P15. [IA](06-ia.md).

[Retour à l'index](00-index.md)