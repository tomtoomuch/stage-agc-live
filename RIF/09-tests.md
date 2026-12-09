# Tests et qualification

Des intitulés de PR mentionnent des tests Windows, des tests fail-closed, des contrôles de contrats et des diagnostics. Linear indique un ticket de qualification terminé et un autre en revue.

Aucun test n'a été exécuté dans cet audit. Les résultats CI, les preuves physiques et les critères de recette restent à examiner. Un statut Done ne suffit pas à démontrer tous les critères de qualification.

[Retour à l'index](00-index.md)

## Campagnes de qualification

Les descriptions des PR rapportent des tests unitaires, des tests de contrats, des contrôles statiques, des exécutions CI Linux/Windows et des recettes locales. Les suites successives se recouvrent : ne pas additionner leurs résultats. Une qualification locale backend sous Docker et une qualification locale du client Windows sont rapportées, sans vérification indépendante des journaux dans cette étape.

Pour chaque preuve, relever en privé le SHA exact, le profil, le nombre de PASS/FAIL/SKIP, les exclusions, la date et le lien du rapport. Distinguer test synthétique, runner natif et recette physique. Candidats BC03 C5/C8.

## Vérification directe des métadonnées CI

Quatre runs et leurs jobs ont été consultés auprès de GitHub. Un échec Windows confirmé, deux succès Windows sur des runs distincts et un succès du profil coordonné. Les autres jobs de ces runs sont ignorés. Un échec historique de workflow documentaire a été suivi d'une deuxième tentative réussie au même SHA ; la cause initiale n'est pas établie. Ces vérifications portent sur les verdicts GitHub, non sur la lecture exhaustive des logs ou une réexécution.
