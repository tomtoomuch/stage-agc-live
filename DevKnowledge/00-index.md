# DevKnowledge — dossier de preuves RNCP 37827

Audit documentaire indépendant — 9 décembre 2026.

Source en lecture seule : [DevKnowledge, arbre dev audité](https://github.com/tomtoomuch/DevKnowledge/tree/429990d68d95477ff7c923d4c7c09ec797625b61). Le README de cet arbre décrit des états historiques de chat et DOC-41 ; ne pas les confondre avec une promotion effective. Référentiel : [France compétences RNCP37827](https://www.francecompetences.fr/recherche/rncp/37827/).

## Méthode
Distinguer code inventorié, comportement documenté, qualification historique rapportée, conception et projet futur. Aucun test rejoué lors de cet audit. Les contributions personnelles restent à établir avant soutenance.

## Synthèse initiale
Le socle Angular/Express/FastAPI/MongoDB, le Superviseur, les tests et les migrations RNCP figurent dans l'arbre dev. Le README documente CRUD, classification, relations, identité locale, stockage PostgreSQL optionnel et métriques SQLite. RAG, MCP et MLOps sont indiqués comme futurs dans la feuille de route consultée ; les branches candidates doivent être examinées séparément. Les 56 tables du MLD sont logiques, non un inventaire physique.

## Navigation prévue
01 Contexte ; 02 Architecture ; 03 Données ; 04 Backend ; 05 Frontend ; 06 IA ; 07 Sécurité ; 08 DevOps ; 09 Tests ; 10 Cartographie RNCP ; 11 Preuves ; 12 Écarts.


## V0.2 — comparaison des branches

Arbres complets non tronqués : main 43 entrées, chat 348, candidat MCP 375, candidat RNCP 349 (fichiers et répertoires). Les SHA sont fixés dans les sources des notes. Le candidat MCP apporte des sources déclaratives, des révisions et trois outils de lecture ; il corrige le constat historique de la V0.1. La qualification RNCP multi-moteurs est documentée sur un candidat distinct. Aucun test rejoué.

- [01-contexte](01-contexte.md)
- [02-architecture](02-architecture.md)
- [03-donnees](03-donnees.md)
- [04-backend](04-backend.md)
- [05-frontend](05-frontend.md)
- [06-ia](06-ia.md)
- [07-securite](07-securite.md)
- [08-devops](08-devops.md)
- [09-tests](09-tests.md)
- [10-cartographie-rncp](10-cartographie-rncp.md)
- [11-preuves](11-preuves.md)
- [12-ecarts](12-ecarts.md)


## V0.3

Lecture complémentaire du client Angular, des archives, du stockage SQLite, des sessions, des jetons et du workflow CI. Deux statuts CI confirmés par API GitHub. Voir P14–P19. Les constats de la V0.1 sur MCP sont remplacés par la V0.2 ; les qualifications restent liées à leur SHA.


## V0.4

[Historique Git et intégrations](13-historique-git.md) : 23 branches comparées à dev, PR 22 fusionnée et promotion DOC-24 identifiée. Les candidats MCP et RNCP divergent de dev. Attribution Git des 100 premiers commits observée, contribution personnelle non démontrée.


## V0.5

Diffs des cinq ensembles divergents examinés ; qualification de latence documentée ; 13 jobs CI historiques vérifiés sur trois runs. Voir [historique](13-historique-git.md) et [tests](09-tests.md).
