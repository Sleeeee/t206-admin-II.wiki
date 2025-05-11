# Mise en place d'un service LDAP

## Introduction
Actuellement, nous avons deux serveurs mail (Docker Mailserver), tournant chacun sur un de nos VPS. Ces deux serveurs étant virtuellement isolés, des incohérences peuvent survenir, par exemple lors de la création d'un utilisateur sur un serveur, où le changement ne serait pas répercuté sur le deuxième serveur. Il est intéressant dans ce cas, d'implémenter le protocole LDAP (Lightweight Directory Access Protocol), qui nous permettrait une gestion centralisée des ressources.

## Serveur LDAP
Pour mettre en place le serveur LDAP, nous allons employer l'image Docker [`bitnami/openldap`](https://hub.docker.com/r/bitnami/openldap), solution open-source du protocole. Il suffit juste de l'ajouter à notre infrastructure Compose mail avec les ports, volumes et variables d'environnement nécessaires : 
```
```

## Configuration du serveur mail