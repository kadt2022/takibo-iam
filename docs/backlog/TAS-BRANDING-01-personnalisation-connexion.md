# TAS-BRANDING-01 — Personnalisation de la page de connexion

**Statut :** BACKLOG — à préciser et valider ultérieurement  
**Dépendances :** TAS-GRANTS-03-B ; ne bloque pas TAS-GRANTS-04.

## Objectif
Permettre une personnalisation visuelle contrôlée de la page hébergée par TAKIBO, notamment par Organization. Le modèle de priorité entre thème client OAuth et thème Organization reste à décider.

## Périmètre envisagé
- Nom affiché, logo local contrôlé et couleurs validées.
- Résolution côté serveur depuis un contexte client/Organization fiable ; fallback standard TAKIBO.
- Aucun HTML, JavaScript, CSS arbitraire, iframe ou ressource distante non autorisée.
- Aucun changement des frontières d'identité, des règles d'authentification ou des grants OAuth.
- Administration, stockage, UX et règles de priorité à spécifier avant implémentation.

## Critères provisoires
- La page standard fonctionne sans configuration de thème.
- Deux contextes autorisés peuvent afficher des thèmes distincts sans fuite inter-Organization.
- Une configuration absente ou invalide utilise le thème standard.
- Les protections navigateur et les tests de non-régression de 03-B restent valides.

Ce récit ne reçoit pas de priorité de développement immédiate.
