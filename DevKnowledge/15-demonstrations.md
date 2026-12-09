# Plan de démonstrations — à exécuter par le candidat

Propositions de recette, aucun résultat nouveau revendiqué. Utiliser une copie locale isolée, corpus synthétique, secrets hors dépôt public. Les commandes exactes doivent être vérifiées contre le README du SHA retenu.

| Démo | Précondition | Action | Résultat attendu | Preuve à conserver |
|---|---|---|---|---|
| D1 CRUD | dev, compte autorisé | Créer, lire, modifier, rejouer ancienne révision | 412 sur révision périmée ; état intact | Requêtes et réponses expurgées |
| D2 SQL | overlay RNCP isolé | Migrer, interroger et créer une preuve | Contraintes et liens cohérents | SQL, résultats, schéma |
| D3 Identité | deux comptes de rôles distincts | Authentifier puis tenter une action interdite | Refus sans mutation | Statuts et état avant/après |
| D4 Supervision | services locaux jetables | Arrêter puis rétablir une dépendance | Readiness dégradée puis restaurée | Chronologie, métriques |
| D5 MCP | candidat 3767da5 | Appeler les trois outils sur corpus synthétique | Sources, révisions et relations attendues | Trace stdio expurgée |
| D6 IA | candidat MCP, modèles locaux | Rejouer benchmark et analyser contenus vides | Résultat mesuré, même négatif | Paramètres, sorties, recommandation |
| D7 Incident | fixture reproduisant un défaut | Reproduire, corriger sur copie autorisée, tester | Test de non-régression | Diff, test, documentation |

D1–D4 ne démontrent pas à eux seuls une application intégrant un modèle IA. D5–D6 ne remplacent pas une API REST de modèle, son intégration et sa chaîne MLOps. Ne pas modifier le dépôt DevKnowledge dans le cadre de ce dossier.

## Oral
Pour chaque démonstration : besoin, architecture, fonction clé, alternative, preuve, limite, contribution individuelle. Les résultats attendus ne sont pas des résultats acquis.

[Retour à l'index](00-index.md)