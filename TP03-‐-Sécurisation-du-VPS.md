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
DenyUsers       root
```
Il est ensuite nécessaire de redémarrer le service SSH avec `sudo systemctl restart sshd`

- [X] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```
sudo apt install ufw
sudo ufw allow 52177/tcp 53/tcp 53/udp
sudo ufw enable
```
Ces commandes permettent d'installer le pare-feu `ufw`, autoriser le trafic sur les ports SSH et DNS, et activer le service.

- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 
