# Développements frontend

Angular fournit selon le README la liste, la recherche globale, les filtres, les favoris, les formulaires spécialisés, les tags, technologies et relations. Les filtres serveur portent sur le corpus entier, avant pagination. Les modifications utilisent les révisions ; Nginx ne doit pas créer un second chemin API. L'arbre contient aussi les composants d'administration des utilisateurs et de monitoring GPU/services et des tests de services Angular. L'interface RNCP complète n'est pas attestée par cette lecture.

BC03 : interfaces et fonctionnalités ; accessibilité et recette visuelle à démontrer. Sources : [README.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/README.md) ; fichiers inventoriés [frontend/ui-app/src/app/app.component.ts](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/frontend/ui-app/src/app/app.component.ts) et [frontend/ui-app/src/app/components/user-admin.component.ts](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/frontend/ui-app/src/app/components/user-admin.component.ts).

[Retour à l'index](00-index.md)


## V0.3 — contrat HTTP Angular

[KnowledgeApiService](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/frontend/ui-app/src/app/services/knowledge-api.service.ts) utilise HttpClient injecté, Observable typés et HttpParams pour sept filtres facultatifs, skip et limit. GET individuel, POST et PATCH observent la réponse complète afin de conserver les en-têtes ; PATCH et DELETE transmettent If-Match. encodeURIComponent protège le segment identifiant. revisions et revision exposent l'historique, avec pages de dix. Le service utilise une URL relative vers la Gateway, sans adresse KMS directe. Preuve BC03 de séparation transport/interface ; recette visuelle et accessibilité non vérifiées.
