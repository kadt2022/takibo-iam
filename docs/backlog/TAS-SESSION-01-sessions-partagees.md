# TAS-SESSION-01 — Sessions navigateur partagées

**Statut :** BACKLOG — à préciser et valider ultérieurement  
**Dépendances :** TAS-GRANTS-03-B ; ne bloque pas l'implémentation de TAS-GRANTS-04 sur une instance. Obligatoire avant exploitation multi-instance du parcours navigateur.

## Objectif
Rendre la session TAS disponible entre instances sans imposer Redis. Le stockage de référence envisagé est Spring Session JDBC avec PostgreSQL.

## Périmètre reporté de 03-B
- Dépendance Spring Session JDBC, migrations Flyway des tables et index techniques.
- Expiration d'inactivité configurable, durée absolue maximale de 8 heures configurable, nettoyage et exploitation.
- Session opaque, renouvellement après authentification et invalidation cohérente au logout.
- Aucun credential, secret OAuth, token brut ni snapshot RBAC faisant autorité dans le stockage.
- Préserver l'isolation Organization et le contrat du principal humain.

## Critères provisoires
- Création et lecture de session sur deux instances logiques utilisant PostgreSQL réel.
- Expiration, invalidation et nettoyage vérifiés ; aucune régression du login REST ni des grants existants.
- Configuration de production documentée, sans Redis obligatoire.
- Les politiques de révocation globale, d'époque de sécurité et le SSO avancé restent à définir dans leurs récits respectifs.

Le détail du contrat de persistance et les critères définitifs devront être approuvés avant développement.
