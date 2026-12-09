# Catalogue des preuves — version publique

| ID | Source privée consultée | Résultat |
|---|---|---|
| R01 | GitHub, recherche PR auteur, dépôt orchestration | 13 PR : 6 ouvertes, 7 fermées |
| R02 | GitHub, recherche PR auteur, dépôt service | 6 PR : 2 ouvertes, 4 fermées |
| R03 | GitHub, recherche PR auteur, dépôt client | 14 PR : 4 ouvertes, 10 fermées |
| R04 | Linear, tickets assignés au compte | 6 tickets, pagination terminée |

Consultation le 9 décembre 2026. Les références unitaires privées ne sont pas publiées. Les résultats sont des métadonnées, pas une preuve d'exécution ou d'attribution individuelle. Constituer un registre détaillé hors dépôt public, avec URL, date, rôle, commit, CI et validation.

[Retour à l'index](00-index.md)

## Compléments de l'inventaire

| ID | Nature | État |
|---|---|---|
| R05 | Descriptions des 33 PR | Examinées |
| R06 | Trois fusions de convergence Git | Métadonnées de fusion constatées |
| R07 | Deux fusions GUI/installateur Windows | Métadonnées de fusion constatées |
| R08 | Qualification Docker et Windows | Résultats rapportés, journaux à vérifier |
| R09 | Organisation en trois agents spécialisés | Description de PR, attribution humaine à établir |

Les identifiants sont des repères documentaires publics, non des références aux systèmes internes. Les chiffres détaillés et liens privés sont à conserver dans un registre autorisé.

## Attribution individuelle et vérification CI

| ID | Contribution | Rôle attesté par les métadonnées | Limite | RNCP |
|---|---|---|---|---|
| R10 | Qualification de communications | Rapports et revue sous le compte du stagiaire | Reçus physiques à vérifier | BC03 C4/C5/C8 |
| R11 | Inventaire serveur | Création du ticket et suivi | Recette physique non établie | BC01 C1/C3 |
| R12 | Incident CI Windows | Création du ticket et rapport d'investigation | Cause finale non établie | BC03 C5/C8 |
| R13 | Durcissement | Création, assignation et commentaires | Qualification complète non établie | BC03 C1/C4 |
| R14 | Intégration distante | Création et suivi documenté | Autorité de validation distincte | BC03 C2/C4/C7 |
| R15 | Transport distribué | Reprise du lead explicitement documentée | Attribution des travaux antérieurs à préciser | BC03 C2/C3/C5/C6 |
| R16 | Client Windows | PR associées au compte | Distinguer réalisation et supervision | BC03 C2/C4/C5 |

Recherche Linear : cinq tickets créés, six assignés lors du relevé initial, huit distincts. Les commentaires attestent une activité du compte, non une rédaction humaine sans assistance. Quatre runs CI et leurs jobs ont été vérifiés directement : trois succès, un échec. Les jobs ignorés ne sont pas des succès. Les références unitaires restent privées.

## Dossier de preuves consolidé — revue ciblée du code

| ID | Artefact vérifié dans les diffs | Justification | Limite |
|---|---|---|---|
| R17 | Diagnostic SQL : script, tests, procédure (3 fichiers) | BC01 C2, BC03 C8 | Exécution physique à corroborer |
| R18 | Service métier, LAB SQLite, tests de contraintes (6 fichiers) | BC01 C4, BC03 C2/C4 | LAB distinct de la production |
| R19 | Corrélation de résultats et tests (3 fichiers) | BC03 C4/C5 | Attribution individuelle fine à établir |
| R20 | Inventaire, CLI, profil CI, tests et documentation (5 fichiers) | BC01 C1/C3, BC03 C5 | Inventaire physique non attesté |
| R21 | Adaptateur MCP, entrée applicative et tests (3 fichiers) | BC03 C2/C4 | Fusion distincte de l'activation |
| R22 | Client desktop, authentification, historique, runtime, packaging et tests (29 fichiers) | BC03 C1/C4/C5/C6/C7 | Candidat, non release qualifiée |

### Préparation de la soutenance

Pour chaque étude : expliquer le besoin, le rôle personnel, les choix et alternatives, présenter un extrait synthétique autorisé, démontrer les tests et exposer les limites. Les références privées doivent être conservées dans un registre à accès autorisé. Les preuves R01–R22 sont des pistes documentaires, non une validation de diplôme.

### Limites de consolidation

La revue des diffs est ciblée sur six PR parmi les 33 recensées. Les commits hors PR, la pagination restante des discussions, les journaux CI complets, les reçus physiques et la distinction entre travail humain et travail assisté restent à approfondir. Ne pas présenter ce dossier comme exhaustif.
