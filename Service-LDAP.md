# Mise en place d'un service LDAP

## Introduction
Actuellement, nous avons deux serveurs mail (Docker Mailserver), tournant chacun sur un de nos VPS. Ces deux serveurs étant virtuellement isolés, des incohérences peuvent survenir, par exemple lors de la création d'un utilisateur sur un serveur, où le changement ne serait pas répercuté sur le deuxième serveur. Il est intéressant dans ce cas, d'implémenter le protocole LDAP (Lightweight Directory Access Protocol), qui nous permettrait une gestion centralisée des ressources.

## Serveur LDAP
### Infrastructure
Pour mettre en place le serveur LDAP, nous allons employer l'image Docker [`bitnami/openldap`](https://hub.docker.com/r/bitnami/openldap), solution open-source du protocole. Nous commençons par l'ajouter à notre infrastructure Compose mail avec les ports, volumes et le fichier d'environnement nécessaires : 
```
services:
  mail:
    ...

  ldap:
    image: bitnami/openldap:latest
    container_name: ldap
    env_file: ldap.env
    volumes:
      - openldap_data:/bitnami/openldap
      - ../../letsencrypt/:/etc/letsencrypt/

volumes:
  openldap_data:
```

Nous observons ici la définition de volumes pour la persistence des données et pour récupérer notre certificat Let's Encrypt. En ce qui concerne le fichier d'environnement, Nous instancions toutes les variables nécessaires au bon fonctionnement du conteneur comme indiqué sur [sa page Docker Hub](https://hub.docker.com/r/bitnami/openldap/). En ce qui concerne les ports, nous emploierons les ports 1389 et 1636, sélectionnés par défaut par Bitnami en alternative aux ports privilégiés 389 et 636, respectivement pour LDAP et LDAPS (chiffrement TLS). Étant donné que notre infrastructure est pour le moment assez basique, nous évitons de les exposer sur l'hôte par souci de sécurité.

```
LDAP_ADMIN_USERNAME=[redacted]
LDAP_ADMIN_PASSWORD=[redacted]
LDAP_ROOT=dc=m1-9,dc=ephec-ti,dc=be

LDAP_ENABLE_TLS=yes
LDAP_REQUIRE_TLS=yes
LDAP_TLS_CERT_FILE=/etc/letsencrypt/live/m1-9.ephec-ti.be/cert.pem
LDAP_TLS_KEY_FILE=/etc/letsencrypt/live/m1-9.ephec-ti.be/privkey.pem
LDAP_TLS_CA_FILE=/etc/letsencrypt/live/m1-9.ephec-ti.be/chain.pem
```

### Initialisation du domaine
Afin d'initialiser correctement le serveur LDAP, il est nécessaire d'utiliser un script `.ldif` permettant la définition du domaine et d'une unité organisationnelle, les unités de base de LDAP. Notre structure est très basique et ne reprend pour l'instant qu'une unité organisationnelle pour les utilisateurs mail. Voici le contenu de `base.ldif`, qui sera exécuté lors du lancement du conteneur : 
```
# Domain Definition
dn: dc=m1-9,dc=ephec-ti,dc=be
objectClass: top
objectClass: dcObject
objectClass: organization
o: Woodytoys
dc: m1-9

# Users Organizational Unit
dn: ou=Users,dc=m1-9,dc=ephec-ti,dc=be
objectClass: organizationalUnit
ou: User
```

## Configuration du serveur mail