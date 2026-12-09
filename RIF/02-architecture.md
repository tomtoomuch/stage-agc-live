# Architecture

Les intitulés des contributions montrent trois périmètres complémentaires : orchestration et communication, service distant, client Windows. Les travaux portent sur les contrats d'interface et la convergence avec les composants existants.

Compétence candidate : concevoir une architecture applicative et justifier les frontières entre composants. Un diagramme expurgé et une décision d'architecture personnellement argumentée restent à produire.

[Retour à l'index](00-index.md)

## Étude de cas : réutilisation des composants

Le besoin est de fournir un client local et des interfaces distantes sans dupliquer les moteurs existants. Les contributions décrivent une séparation entre interface, orchestration, persistance et services. L'analyse statique d'un composant Python avant son exécution constitue une démarche de réduction du risque d'intégration. La comparaison entre réutilisation et réécriture doit être argumentée à l'oral. Preuve candidate : BC03 C2.
