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

Une fois cela fait, nous pouvons lancer le Docker Compose une première fois et vérifier la bonne instanciation de la structure LDAP en analysant le contenu de l'unité `users`, créée par défaut par Bitnami : 
```
docker exec ldap ldapsearch -x -H ldaps://localhost:1636 -D "cn=admin,dc=m1-9,dc=ephec-ti,dc=be" -w [redacted] -b "ou=users,dc=m1-9,dc=ephec-ti,dc=be" -s base
# extended LDIF
#
# LDAPv3
# base <ou=users,dc=m1-9,dc=ephec-ti,dc=be> with scope baseObject
# filter: (objectclass=*)
# requesting: ALL
#

# users, m1-9.ephec-ti.be
dn: ou=users,dc=m1-9,dc=ephec-ti,dc=be
objectClass: organizationalUnit
ou: users

# search result
search: 2
result: 0 Success

# numResponses: 2
# numEntries: 1
```
Ceci nous indique que le schéma existe, il nous faut à présent créer nos utilisateurs.

### Création d'utilisateurs
Le premier problème que nous rencontrons est le hashing de mots de passe. Pour ajouter de nouveaux utilisateurs, il faut entrer un mot de passe préalablement hashé. Pour cela, nous utiliserons `slappasswd` pour générer nos hash. Voici un exemple : 
```
docker exec -it ldap sh
$ slappasswd
New password:
Re-enter new password:
{SSHA}mA1EU3YExy/GU3IUH1lRvrj8P02uAD9H
```
Nous pouvons maintenant nous servir de l'utilitaire `ldapadd` afin de créer de nouveaux utilisateurs : 
```
docker exec -i ldap bash -c 'ldapadd -x -H ldaps://localhost:1636 -D "cn=admin,dc=m1-9,dc=ephec-ti,dc=be" -w [redacted] << EOF
dn: uid=yves,ou=users,dc=m1-9,dc=ephec-ti,dc=be
objectClass: inetOrgPerson
uid: yves
sn: Yves
cn: Yves Delvigne
mail: yd@m1-9.ephec-ti.be
userPassword: [redacted]
EOF
adding new entry "uid=yves,ou=users,dc=m1-9,dc=ephec-ti,dc=be"
```

Note : l'utilisation d'un fichier interne avec `EOF` ne fonctionne pas sous Docker, c'est pourquoi nous contournons ce problème en donnant cette instruction à `bash`.

Pour vérifier que l'utilisateur soit bien créé, on réutilise `ldapsearch`. Parmi les entrées affichées, nous distinguons : 
```
# yves, users, m1-9.ephec-ti.be
dn: uid=yves,ou=users,dc=m1-9,dc=ephec-ti,dc=be
objectClass: inetOrgPerson
uid: yves
```

## Configuration du serveur mail
Maintenant qu'il est possible de créer des utilisateurs de façon centralisée, nous allons configurer le serveur mail afin de récupérer les informations utilisateur via LDAP. Heureusement pour nous, Docker Mailserver fournit une [documentation](https://docker-mailserver.github.io/docker-mailserver/v10.2/config/advanced/auth-ldap/) à ce sujet.