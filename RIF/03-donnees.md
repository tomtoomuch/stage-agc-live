# Données

Des contributions portent sur la persistance, les migrations SQLite, la journalisation structurée et la gestion de messages. Un chantier comprend une expérimentation de contrat de données en environnement isolé.

Ces sujets illustrent des problématiques de cohérence et de cycle de vie des données. Ils ne démontrent pas à eux seuls un ETL, une extraction SQL analytique ou la conformité RGPD. Les migrations effectivement appliquées et les contrôles d'intégrité restent à vérifier.

[Retour à l'index](00-index.md)

## Études de cas Data

### Diagnostic SQL automatisé

Un outil Python effectue des requêtes SELECT en lecture seule sur SQLite, sélectionne les données utiles et produit un rapport borné. La démarche associe extraction, minimisation et restitution. Préparer une démonstration sur une base synthétique : requête, schéma, résultats attendus et tests. Candidats BC01 C1/C2.

### Inventaire de fichiers

Un autre outil Python collecte les métadonnées de fichiers, les classe et propose un rapport JSON sans modifier les ressources. Candidats BC01 C1/C3 ; l'agrégation multisource et le nettoyage restent à démontrer. La proposition n'est pas fusionnée.

### Modélisation et migrations

Les travaux sur les contrats métier, le laboratoire SQLite et les migrations illustrent les choix de persistance et de réversibilité. Produire un modèle logique expurgé et une démonstration de migration sur données fictives. Candidat BC01 C4 ; conformité RGPD à établir séparément.
