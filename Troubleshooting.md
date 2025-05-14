# 1. Bug report

Cette section doit être publiée à deux endroits : 
- dans la section Issues de votre repository de groupe
- dans la page Wiki contenant l'ensemble de votre rapport de troubleshooting

> Un descriptif du bug, avec des screenshots illustrant les symptômes, avec :  
	- le résultat normalement attendu
	- le résultat obtenu (bug)

Nous sommes au point 1.4 du tp7 et c'est le moment de lancer notre conteneur de mail mais, malheureusement celui ci crash.

Le  résultat attendu est bien évidemment de pouvoir lancer le conteneur de mail.

Cependant c'est ceci que nous avons eu en output :

```
'mail.m1-9.ephec-ti.be', 'm1-9.ephec-ti.be'
2025-04-05 08:01:55+00:00 ERROR start-mailserver.sh: _find_letsencrypt_domain | LETSENCRYPT_DOMAIN appears to be misconfigured, please verify.
2025-04-05 08:01:55+00:00 ERROR start-mailserver.sh: Shutting down
2025-04-05 08:01:56,061 WARN exited: mailserver (exit status 1; not expected)
2025-04-05 08:01:56,062 WARN received SIGTERM indicating exit request
2025-04-05 08:02:11+00:00 INFO start-mailserver.sh: Welcome to docker-mailserver v15.0.2
2025-04-05 08:02:11+00:00 INFO start-mailserver.sh: Checking configuration
2025-04-05 08:02:11+00:00 INFO start-mailserver.sh: Configuring mail server
2025-04-05 08:02:11+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -e s|include_try /usr/share/dovecot/protocols.d|include_try /etc/dovecot/protocols.d|g /etc/dovecot/dovecot.conf)
2025-04-05 08:02:11+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -r -e s|^(\s*)#?(mail_plugins =).*|\1\2 $mail_plugins sieve|g -e s|^#?(lda_mailbox_autocreate =).*|\1 yes|g -e s|^#?(postmaster_address =).*|\1 postmaster@m1-9.ephec-ti.be|g -e s|^#?(hostname =).*|\1 mail.m1-9.ephec-ti.be|g /etc/dovecot/conf.d/15-lda.conf)
2025-04-05 08:02:11+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -e s|#ssl = yes|ssl = yes|g /etc/dovecot/conf.d/10-master.conf)
2025-04-05 08:02:11+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -e s|#ssl = yes|ssl = required|g /etc/dovecot/conf.d/10-ssl.conf)
2025-04-05 08:02:11+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -e s|#port = 993|port = 993|g /etc/dovecot/conf.d/10-master.conf)
2025-04-05 08:02:11+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i s|quota_max_mail_size =.*|quota_max_mail_size = 10M|g /etc/dovecot/conf.d/90-quota.conf)
2025-04-05 08:02:11+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i s|quota_rule = \*:storage=.*|quota_rule = *:storage=0|g /etc/dovecot/conf.d/90-quota.conf)
2025-04-05 08:02:11+00:00 ERROR start-mailserver.sh: Cannot find a valid DOMAIN for '/etc/letsencrypt/live/<DOMAIN>/', tried: ''mail.m1-9.ephec-ti.be', 'm1-9.ephec-ti.be'
2025-04-05 08:02:11+00:00 ERROR start-mailserver.sh: _find_letsencrypt_domain | LETSENCRYPT_DOMAIN appears to be misconfigured, please verify.
2025-04-05 08:02:11+00:00 ERROR start-mailserver.sh: Shutting down
2025-04-05 08:02:12,566 WARN exited: mailserver (exit status 1; not expected)
2025-04-05 08:02:12,568 WARN received SIGTERM indicating exit request
2025-04-05 08:02:40+00:00 INFO start-mailserver.sh: Welcome to docker-mailserver v15.0.2
2025-04-05 08:02:40+00:00 INFO start-mailserver.sh: Checking configuration
2025-04-05 08:02:40+00:00 INFO start-mailserver.sh: Configuring mail server
2025-04-05 08:02:40+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -e s|include_try /usr/share/dovecot/protocols.d|include_try /etc/dovecot/protocols.d|g /etc/dovecot/dovecot.conf)
2025-04-05 08:02:40+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -r -e s|^(\s*)#?(mail_plugins =).*|\1\2 $mail_plugins sieve|g -e s|^#?(lda_mailbox_autocreate =).*|\1 yes|g -e s|^#?(postmaster_address =).*|\1 postmaster@m1-9.ephec-ti.be|g -e s|^#?(hostname =).*|\1 mail.m1-9.ephec-ti.be|g /etc/dovecot/conf.d/15-lda.conf)
2025-04-05 08:02:40+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -e s|#ssl = yes|ssl = yes|g /etc/dovecot/conf.d/10-master.conf)
2025-04-05 08:02:40+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -e s|#ssl = yes|ssl = required|g /etc/dovecot/conf.d/10-ssl.conf)
2025-04-05 08:02:40+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i -e s|#port = 993|port = 993|g /etc/dovecot/conf.d/10-master.conf)
2025-04-05 08:02:40+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i s|quota_max_mail_size =.*|quota_max_mail_size = 10M|g /etc/dovecot/conf.d/90-quota.conf)
2025-04-05 08:02:40+00:00 ERROR sedfile: No difference after call to 'sed' in 'sedfile' (sed -i s|quota_rule = \*:storage=.*|quota_rule = *:storage=0|g /etc/dovecot/conf.d/90-quota.conf)
2025-04-05 08:02:40+00:00 ERROR start-mailserver.sh: Cannot find a valid DOMAIN for '/etc/letsencrypt/live/<DOMAIN>/', tried: ''mail.m1-9.ephec-ti.be', 'm1-9.ephec-ti.be'
2025-04-05 08:02:40+00:00 ERROR start-mailserver.sh: _find_letsencrypt_domain | LETSENCRYPT_DOMAIN appears to be misconfigured, please verify.
2025-04-05 08:02:40+00:00 ERROR start-mailserver.sh: Shutting down
2025-04-05 08:02:41,686 WARN exited: mailserver (exit status 1; not expected)
2025-04-05 08:02:41,687 WARN received SIGTERM indicating exit request
```

> Un descriptif du système dans lequel le bug se produit

Voici notre infra:
```
├── t206-admin-II
│   ├── letsencrypt
│   ├── services
│   │    ├──  mail
│   │    │      ├──  compose.yaml
│   │    │      ├──  mailserver.env
```

> logiciels utilisés (avec leur version)

Nous utilisons :
 - docker-mailserver:latest
 - docker 28.0.2

>configurations utilisées (pointeurs vers les fichiers)

 [Lien vers les fichiers de configuration](https://github.com/Sleeeee/t206-admin-II/tree/main/services/troubleshooting)
 
> Les étapes précises pour reproduire le bug

Fondamentalement il faut tout faire jusqu'au point 1.4 du tp7 mais voici une version résumée.

- Faire les records dns liés au mail.

- Générer les fichiers nécessaires "compose.yaml" et "mailserver.env" grâce à cette commande :
  
 ```
 DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
 wget "${DMS_GITHUB_URL}/compose.yaml" 
 wget "${DMS_GITHUB_URL}/mailserver.env"
 
 ```

- Générer un certificat avec cerbot (préférablement comme dans notre architecture si vous voulez recréer précisément, sinon ne pas oublier de changer le chemin du certificat letsencrypt.)

- Remplir ces fichiers de config comme dans les exemples écrits ci dessus.

# 2. Analyse du problème

Dans cette section, vous listez systématiquement tous les symptômes collectés.  Pour chaque étape, vous donnez, brièvement mais précisément : 
> la commande ou l'outil utilisé, et dans quel contexte (machine source et machine cible notamment)
> le résultat obtenu  (screenshot)
> la conclusion que vous tirez de cette étape d'analyse

## Trace WireShark

Même si la présence d'une trace wireshark est requise, nous faisons le choix de ne pas en mettre dans ce rapport.
Nous ne trouvons pas pertinent, la présence de cette trace dans le rapport puisque dans notre cas, le service n'est pas lancé. Il n'y aura donc aucun trafic pertinent pour l'analyse de symptôme du bug.

## Exemple de premier symptôme
- Commande : depuis un poste client sur Internet, effectuer un ```ping www.lx-y.ephec-ti.be```. 
- Résultat obtenu : 100% de perte, request timeout
- Conclusions : 
	- Le ping a pu partir vers une adresse IP => La résolution DNS a renvoyé une adresse
	- Le ping n'est pas revenu => l'hôte est down ou les messages ICMP sont filtrés.  
## Second symptome
- Commande : Sur le vps, j'effectue un ´docker logs mailserver´, afin d'accéder au log du conteneur.
- Résultat obtenu : 

´´´
2025-04-05 08:26:48+00:00 INFO start-mailserver.sh: Welcome to docker-mailserver v15.0.2
2025-04-05 08:26:48+00:00 INFO start-mailserver.sh: Checking configuration
2025-04-05 08:26:52+00:00 INFO start-mailserver.sh: Configuring mail server
2025-04-05 08:26:52+00:00 ERROR start-mailserver.sh: Cannot find a valid DOMAIN for '/etc/letsencrypt/live/<DOMAIN>/', tried: ''mail.m1-9.ephec-ti.be.', 'm1-9.ephec-ti.be.'
2025-04-05 08:26:52+00:00 ERROR start-mailserver.sh: _find_letsencrypt_domain | LETSENCRYPT_DOMAIN appears to be misconfigured, please verify.
2025-04-05 08:26:52+00:00 ERROR start-mailserver.sh: Shutting down
2025-04-05 08:26:53,405 WARN exited: mailserver (exit status 1; not expected)
2025-04-05 08:26:53,405 WARN received SIGTERM indicating exit request
´´´
- Conclusions : .... 

# 3. Explication du problème 
Détaillez ici ce qui posait problème  : 
- Le bug en lui-même : ligne de config erronnée, opération non effectuée, ... 
	- Ex : le serveur DNS n'a pas été redémarré après modification du fichier de zone
- L'explication : pourquoi cette erreur a mené aux symptômes observés.  
	- Ex : Tant que les configurations ne sont pas rechargées par ex. par un redémarrage, le serveur continue sur la version du fichier de zone qu'il a en mémoire, sans tenir compte des changements effectués sur le disque.  

# 4. Correction du bug
Donner les étapes pour corriger le bug. 

# 5. Validation

## Procédure
>Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.  

1. En premièr lieu, nous allons vérifier que le container est bien lancé grâce à :
```sudo docker container ls```
2. Voir si notre thunderbird est connecté à la boite mail ?
3. voir si je peux envoyer des mails ?

## Vérification
>Appliquez votre procédure et prouvez, en copiant ou en montrant un screenshot du résultat de chaque commande, que votre problème est résolu.  


1. Nous effectuons donc "sudo docker container ls" et vous pouvez voir que sur la dernière ligne, le conteneur mail est "up"

![image](https://github.com/user-attachments/assets/3cc70f46-fca7-4cdb-9f74-4d3b83b4bf53)

2.
