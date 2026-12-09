# Sécurité et conformité

Le candidat DOC-41 transfère l'identité au Superviseur : sessions opaques, RBAC, jetons internes vers KMS, comptes MongoDB distincts. La qualification historique documente le refus des comptes pending, la préservation des sessions indépendantes et la reprise après défaillance. L'API RNCP exige un mode authentifié et un garde réseau ; permissions provisoires knowledge.read/create. Les risques résiduels documentés comprennent HS256, rotation sans kid, TLS/mTLS et audit centralisé. Local-first ne suffit pas à démontrer le RGPD ; sauvegardes non chiffrées signalées.

BC01/BC03 : protection des données et sécurité. Sources : [docs/iterations/doc-41-producer-convergence.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/doc-41-producer-convergence.md) ; [docs/iterations/postgres-rncp-api-2026-11-10.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/iterations/postgres-rncp-api-2026-11-10.md) ; [docs/roadmap.md](https://github.com/tomtoomuch/DevKnowledge/blob/429990d68d95477ff7c923d4c7c09ec797625b61/docs/roadmap.md).

[Retour à l'index](00-index.md)


## V0.2 — contrôle d'accès dans le code

[Gateway app.js](https://github.com/tomtoomuch/DevKnowledge/blob/337d0c00be1b3d20c1c0d2bfc46ca73da85ca1ee/backend/api-gateway/src/app.js) : createApp distingue legacy et supervisor, refuse le mode migré sans authentification ; rejectCrossOrigin vérifie sec-fetch-site et Origin pour les écritures ; middleware session retourne 401/403/503 selon le cas, transmet un jeton KMS en mode migré. Limitation locale login : 10 tentatives par fenêtre de 60 s et adresse socket, stockage mémoire ; pas une protection distribuée. Corps brut limité à 1 Mo, routes RNCP explicitement autorisées. Le KMS vérifie indépendamment les permissions. Ces contrôles ne prouvent pas à eux seuls une conformité réglementaire.


## V0.3 — identité et jetons

[Sessions](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/supervisor/src/identity-sessions.js) : scrypt compatible avec le KMS Python (N=32768, r=8, p=3), comparaison timingSafeEqual, calcul factice si hash absent, garde de révision du compte, jeton aléatoire 32 octets dont seule l'empreinte SHA-256 est stockée, expiration 8 h. Contrôle du compte actif et refus identity_pending. [Jetons internes](https://github.com/tomtoomuch/DevKnowledge/blob/3767da5932450723698121465302898aec154499/backend/supervisor/src/service-tokens.js) : HS256, secret 32 octets, issuer/audience explicites, sujet UUID, scope unique autorisé, iat/exp/jti, durée maximale 60 s. Signature et non chiffrement ; émetteur transitoire, pas preuve OIDC. BC03 sécurité.
