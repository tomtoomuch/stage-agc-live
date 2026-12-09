# Cartographie consolidée RNCP 37827 — V0.6

[France compétences](https://www.francecompetences.fr/recherche/rncp/37827/) (consulté le 9 décembre 2026), niveau 6, Simplon.co. C1… sont des repères locaux, pas des identifiants officiels. Statuts documentaires : Documenté = réalisation étayée sur une partie centrale de la compétence ; Partiel = éléments incomplets ; Non établi = preuve insuffisante. Aucun statut ne vaut validation du jury.

| Repère | Objet résumé | Statut | Preuves et écarts |
|---|---|---|---|
| BC01 C1 | Collecte automatisée | Non établi | Extraction multi-source |
| BC01 C2 | Extraction SQL | Partiel | P09/P16 ; requêtes d'extraction à démontrer |
| BC01 C3 | Agrégation et nettoyage | Partiel | P08/P15 ; normalisation, pas de pipeline multi-source |
| BC01 C4 | Base et protection des données | Partiel | P09/P15/P16 ; import et RGPD à compléter |
| BC01 C5 | API REST de données | Documenté | P07/P08/P14 ; démonstration D1 |
| BC02 C1 | Veille collective | Non établi | Journal de veille et recommandations |
| BC02 C2 | Benchmark IA | Partiel | P12 ; résultats négatifs, recommandation à formaliser |
| BC02 C3 | Paramétrage IA | Partiel | P12 ; configuration expérimentale, intégration non qualifiée |
| BC02 C4 | API REST de modèle | Non établi | MCP ne remplace pas API modèle |
| BC02 C5 | Intégration IA | Non établi | MCP de données seul insuffisant |
| BC02 C6 | Monitoring modèle | Non établi | P16 métriques système seulement |
| BC02 C7 | Tests modèle | Partiel | P12 ; corpus et essais, pas de validation automatisée complète |
| BC02 C8 | Livraison modèle | Non établi | Chaîne MLOps à démontrer |
| BC03 C1 | Analyse du besoin | Partiel | 01-contexte ; accessibilité à compléter |
| BC03 C2 | Architecture | Documenté | 02-architecture, P20/P21 ; intégration IA à compléter |
| BC03 C3 | Coordination | Partiel | P05/P20/P21 ; rôle individuel et contexte MLOps |
| BC03 C4 | Composants et interfaces | Documenté | P07/P14/P17/P18 ; accessibilité et IA à compléter |
| BC03 C5 | CI des tests | Documenté | P02/P03/P04/P19 ; 13 jobs vérifiés |
| BC03 C6 | Livraison application | Partiel | P21 ; promotion Git, livraison automatisée à prouver |
| BC03 C7 | Surveillance | Partiel | P16/P23 ; boucle MLOps et conformité à compléter |
| BC03 C8 | Résolution incidents | Partiel | P05/P13/P23 ; D037 corrigé, LAT-A01 ouvert |

## Modalités d'évaluation

BC01 : mise en situation sur flux de données, rapport individuel et oral. BC02 C1–C3 : cas pratique de sélection/configuration IA ; C4–C8 : mise en service d'un modèle fourni, rapport et démonstration. BC03 C1–C6 : réalisation applicative intégrant l'IA, rapport et démonstration ; C7–C8 : cas pratique de surveillance et résolution d'incident, documentations techniques et oral. Les trois blocs sont requis. Les critères détaillés du certificateur au-delà de la fiche publique ne sont pas attestés ici.

[Preuves](11-preuves.md) · [Fiches](14-fiches-realisations.md) · [Démonstrations](15-demonstrations.md) · [Index](00-index.md)