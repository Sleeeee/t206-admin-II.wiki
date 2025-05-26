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
LDAP_TLS_CERT_FILE=/etc/letsencrypt/live/m1-9.ephec-ti.be/cert.pem
LDAP_TLS_KEY_FILE=/etc/letsencrypt/live/m1-9.ephec-ti.be/privkey.pem
LDAP_TLS_CA_FILE=/etc/letsencrypt/live/m1-9.ephec-ti.be/chain.pem
```

Une fois cela fait, nous pouvons lancer le Docker Compose une première fois et vérifier la bonne instanciation de la structure LDAP en analysant le contenu de l'unité `users`, créée par défaut par Bitnami : 
```
docker exec ldap ldapsearch -x -H ldap://localhost:1389 -D "cn=admin,dc=m1-9,dc=ephec-ti,dc=be" -w [redacted] -b "ou=users,dc=m1-9,dc=ephec-ti,dc=be" -s base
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
docker exec -i ldap ldapadd -x -H ldap://localhost:1389 -D "cn=admin,dc=m1-9,dc=ephec-ti,dc=be" -w [redacted] << EOF
dn: uid=a,ou=users,dc=m1-9,dc=ephec-ti,dc=be
objectClass: inetOrgPerson
objectClass: posixAccount
uid: a
sn: A
cn: aaaa
mail: a@m1-9.ephec-ti.be
userPassword: [redacted]
uidNumber: 1001
gidNumber: 1001
homeDirectory: /home/a
EOF
adding new entry "uid=a,ou=users,dc=m1-9,dc=ephec-ti,dc=be"
```

Pour vérifier que l'utilisateur soit bien créé, on réutilise `ldapsearch`. Parmi les entrées affichées, nous distinguons : 
```
# a, users, m1-9.ephec-ti.be
dn: uid=a,ou=users,dc=m1-9,dc=ephec-ti,dc=be
objectClass: inetOrgPerson
uid: a
```

## Configuration du serveur mail
Maintenant qu'il est possible de créer des utilisateurs de façon centralisée, nous allons configurer le serveur mail afin de récupérer les informations utilisateur via LDAP. Heureusement pour nous, Docker Mailserver fournit une [documentation](https://docker-mailserver.github.io/docker-mailserver/v10.2/config/advanced/auth-ldap/) à ce sujet.

La totalité de la configuration peut être réalisée par le biais de variables d'environnement. La configuration est très basique et tirée de la documentation mentionnée plus haut : 
```
ACCOUNT_PROVISIONER=LDAP

LDAP_SERVER_HOST=ldap://ldap:1389
LDAP_SEARCH_BASE=ou=users,dc=m1-9,dc=ephec-ti,dc=be
LDAP_BIND_DN=cn=admin,dc=m1-9,dc=ephec-ti,dc=be
LDAP_BIND_PW=[redacted]
LDAP_QUERY_FILTER_USER=(mail=%s)
LDAP_QUERY_FILTER_DOMAIN=(mail=*%s)

DOVECOT_USER_FILTER=(&(objectClass=inetOrgPerson)(mail=%n@m1-9.ephec-ti.be))
DOVECOT_USER_ATTRS==uid=5000,=gid=5000,=home=/var/mail/m1-9.ephec-ti.be/%{ldap},=mail=maildir:~/Maildir
DOVECOT_PASS_ATTRS=uid=user,userPassword=password
DOVECOT_MAILBOX_FORMAT=maildir
```

Ces variables permettent le bon fonctionnement du serveur mail, qui se connectera directement au conteneur `ldap` sur le port 1389. Il cherchera dans l'unité organisationnelle `users`, se connectera avec le compte `admin`, et filtrera les utilisateurs pour conserver uniquement ceux dont l'attribut `mail` est défini. Pour récupérer ses mails, on configure également un filtre, et on valide l'existence du compte avec les bons paramètres. Dans notre cas, c'est le user 5000 (`docker`, gérant du conteneur DMS) qui effectue les manipulations. Le répertoire contenant les mails de tous les utilisateurs se trouve comme indiqué en `/var/mail/m1-9.ephec-ti.be`, et chaque utilisateur y dispose d'un sous-dossier.

Une fois tout cela réalisé, il suffit de redémarrer le compose en reconstruisant les conteneurs. Nous pouvons à présent nous connecter via un client mail sur l'adresse `a@m1-9.ephec-ti.be` ainsi qu'envoyer des mails !