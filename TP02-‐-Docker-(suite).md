# TP2 : Suite de la découverte de Docker

Noms des auteurs :  STAS Justin , ARENS Benjamin , VANDERMEULEN Arno
Date de réalisation : 17/02/2025

## 1. Les volumes Docker

Documentez les commandes importantes de cette section. 

```
docker run -p 80:80 --name web --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ custom-nginx
```
Analysons cette commande paramètre par paramètre : 
- `custom-nginx` est le nom de l'image, spécifiant qu'il s'agit de notre image personnelle de serveur web
- `-p 80:80` indique que le port 80 du conteneur est mappé au port 80 de l'hôte
- `--name web-volume` donne un nom personnalisé au conteneur
- Les arguments placés à la suite de `--mount` sont relatifs au volume créé dans le contexte de ce conteneur : 
  * `type=bind` spécifie qu'il s'agit d'un Bind Mount, et donc que le volume est relié à un emplacement accessible par le système hôte
```
docker run -p 80:80 --name web-volume --mount source=mon-volume,target=/usr/share/nginx/html/ custom-nginx
```

Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 

## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
### 2.1. Réseau par défaut

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 
2. Les containers peuvent-ils se joindre via ```ping``` ? 
3. Les containers ont-ils accès à Internet ? 
4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  

>
1. pour trouver l'adress ip j'ai oublier quel réseau j'ai crée donc je vais voir dans mon container quel Network il utilise![Capture d’écran du 2025-02-24 15-32-16](https://github.com/user-attachments/assets/2d8454fc-39e6-415e-b2c5-d598e4dd1c29)![Capture d’écran du 2025-02-24 15-33-53](https://github.com/user-attachments/assets/0967b695-5d28-4076-b407-084e643b4195)
je trouve sa dans mon inspect je vais donc cherche avec la command :                        `docker network inspect <NetworkID>`je trouve bien les 2 container et leur adresse ip
2. oui le ping fonctionnne ![Capture d’écran du 2025-02-23 00-07-07](https://github.com/user-attachments/assets/8844b1fd-a9fa-4df7-8cbf-b07a184ef9df)
3. oui 
![image](https://github.com/user-attachments/assets/02a605ab-6c69-47ef-a2b6-a745a4ca5bdc)
4. c'est toujours mieux de ne changer les adresses mais il ne me semble pas qu'il n'y ai d'incomvégniant a utilise se réseau 

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?
2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

>
1.
![image](https://github.com/user-attachments/assets/fa4abf50-a014-4292-b650-fcc54d19f4f3)
je vois ici qu'il n'y a pas de réponse donc non je n'ai pas de contact entre les container qui ne sont pas sur le meme réseau, par contre il a bien accès a internet ici:
![image](https://github.com/user-attachments/assets/2c72b3ca-6035-45ee-a37e-59c544deabaf)

>2.les deux sont similaire mais ne sont pas dans le même réseau c'est pour quoi il ne peuvent pas se contacter

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 
2. Documentez les commandes importantes. 

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 
2. Quels sont les spécificités de chaque container? 
3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 


### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ?