# Cartographie RNCP 37827

[Référentiel officiel](https://www.francecompetences.fr/recherche/rncp/37827/) — niveau 6, Simplon.co. Les identifiants C1… ci-dessous sont des repères locaux par ordre du bloc, non des codes officiels. Correspondance indicative, sans validation du jury.

| Bloc / repère | Compétence résumée | Preuve candidate / manque |
|---|---|---|
| BC01 C1 | Extraction automatisée | ETL multi-source non établi |
| BC01 C2 | Requêtes SQL | Migrations RNCP ; extraction à démontrer |
| BC01 C3 | Agrégation/nettoyage | Non établi |
| BC01 C4 | Base et protection des données | MLD, MongoDB, PostgreSQL ; conformité à compléter |
| BC01 C5 | API de données | KMS REST |
| BC02 C1 | Veille | Besoin et architecture ; démarche collective à prouver |
| BC02 C2 | Benchmark IA | Non établi |
| BC02 C3 | Configuration IA | Cible Ollama, non qualifiée |
| BC02 C4 | API modèle | Non établi |
| BC02 C5 | Intégration IA | Non établi |
| BC02 C6 | Monitoring modèle | Métriques système seulement |
| BC02 C7 | Tests modèle | Non établi |
| BC02 C8 | Livraison modèle | Non établi |
| BC03 C1 | Analyse besoin | Architecture et objectifs ; accessibilité à compléter |
| BC03 C2 | Conception technique | Architecture et ADR |
| BC03 C3 | Coordination | Rapport DOC-41 ; attribution personnelle à établir |
| BC03 C4 | Composants et interfaces | KMS, Gateway, Angular |
| BC03 C5 | CI tests | CI historique |
| BC03 C6 | Livraison application | Compose/CI ; livraison effective à prouver |
| BC03 C7 | Surveillance | Superviseur ; boucle IA à compléter |
| BC03 C8 | Résolution incidents | D037 ; démonstration individuelle à préparer |

Le référentiel demande des rapports individuels et soutenances, avec démonstrations selon les mises en situation. Les trois blocs doivent être validés. Voir les notes thématiques et le catalogue des preuves.

[Retour à l'index](00-index.md)


## V0.2 — enrichissement des correspondances

BC02 C2 : benchmark Ollama expérimental désormais documenté (voir [IA](06-ia.md)), résultat négatif et limites explicites ; ne pas le présenter comme qualification d'un modèle. BC02 C4/C5 : serveur MCP réel de lecture de données, pas une API de modèle ni une intégration IA complète. BC02 C7 : corpus synthétique et pertinence de recherche, pas une validation du modèle. BC01 C4/C5 : migrations SQL et contrat REST confirmés par lecture du code ; audit de références interbases documenté. BC03 C8 : défaut de validation de titre et readiness PostgreSQL corrigés selon la recette RNCP. Attribution individuelle et preuves d'exécution restent nécessaires.


## V0.3 — preuves complémentaires

BC01 C4 : archives canoniques, intégrité SHA-256 et stockage SQLite relationnel (P15/P16). BC03 C4 : client Angular typé et contrat HTTP (P14), identité et jetons internes (P17/P18). BC03 C5 : workflow multiplateforme et deux statuts CI vérifiés (P19/P03/P04). BC03 C7 : schéma de métriques et validation des observations (P16), sans preuve de monitoring modèle. Ces correspondances restent des preuves candidates.


## V0.5

BC03 C5/C7/C8 : qualification de résilience, seuils d'acceptation, injection de latence, distinction entre anomalie et preuve manquante (P23). Le candidat n'est pas qualifié intégralement : N3 échoué et mesures NON_VERIFIED. Trois campagnes CI historiques totalisent 13 jobs réussis, vérifiés via API. Aucune validation du jury déduite.
