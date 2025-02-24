# TP3 : Sécurisation des VPS

Noms des auteurs :  STAS Justin
Date de réalisation : 20/02/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [X] Mettre à jour le système d'exploitation

```
sudo apt update
sudo apt upgrade
```

- [X] Modifier le port d'écoute SSH par défaut.  

La ligne suivante a été modifiée dans le fichier `/etc/ssh/sshd_config` :
```
Port 52177
```
Il est ensuite nécessaire de redémarrer le service SSH avec `sudo systemctl restart sshd`

- [X] Créer un utilisateur avec des droits restreints

```
sudo adduser -G docker user

```

- [X] Désactiver l'accès SSH de l'utilisateur ```root```

Il suffit d'ajouter la directive suivante dans le fichier `/etc/ssh/sshd_config` :
```
PermitRootLogin no
```
Il est ensuite nécessaire de redémarrer le service SSH avec `sudo systemctl restart sshd`

- [X] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```
sudo apt install ufw
sudo ufw allow 52177/tcp 53/tcp 53/udp
sudo ufw enable
```
Ces commandes permettent d'installer le pare-feu `ufw`, autoriser le trafic sur les ports SSH et DNS, et activer le service.

- [X] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

On peut installer le package avec la commande `sudo apt install fail2ban`. Voici les règles définies dans `/etc/fail2ban/jail.conf` : 
```
[DEFAULT]
bantime = 10m
findtime = 10m
maxretry = 5

[sshd]
port    = ssh
logpath = %(sshd_log)s
backend = %(sshd_backend)s
```

## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  

Sur la machine locale, nous nous rendons dans le dossier `~/.ssh/` et effectuons la commande `ssh-keygen -t ed25519 -a 100`. Nous nommerons la clé id_ed25519_ephec, et pouvons la copier sur le VPS grâce à la commande `ssh-copy-id -i id_ed25519_ephec.pub -p 52177 debian@54.36.181.34`. Il est ensuite possible de se connecter sur le VPS avec `ssh -i ./id_ed25519_ephec -p 52177 'debian@54.36.181.34'`, et en entrant la passphrase entrée précédemment.

Pour enlever l'authentification par mot de passe, on peut ajouter l'instruction `PasswordAuthentication no` dans le fichier `/etc/ssh/sshd_config` et redémarrer le service SSH.

## 3.  Prise en main du VPS

Pour déployer un simple site web, il suffit de démarrer un conteneur Nginx, avec la commande `sudo docker run -d -p 80:80 nginx`, sans oublier de détacher le conteneur, et de le rendre accessible sur le port 80 de l'hôte.

La page web est disponible à l'URL suivante : `http://54.36.181.34/`.
