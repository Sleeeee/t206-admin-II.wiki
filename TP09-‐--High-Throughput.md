# TP9 :  High Throughput on Woodytoys

Noms des auteurs :  ARENS Benjamin, STAS Justin, VANDERMEULEN Arnaud

Date de réalisation : 08/05/25


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

> Expliquez pourquoi l'utilisation de la directive `build` ne convient pas dans le contexte Docker Swarm. 

L'objectif du Swarm est de rendre disponible des services de manière constante grâce à des images Docker. Cependant, si l'image Docker d'un service doit être reconstruite au moment d'activer le service, cela voudrait soit dire que toutes les nodes devraient nécessairement disposer des fichiers demandés par la construction de l'image, ou ben tous les services ne fonctionneraient pas de la même façon (ou pire, crasheraient). C'est pour cela qu'on utilise une image pré-existante (pushée sur notre repository Docker Hub) afin que toutes les nodes aient exactement la même configuration, pour que le serveur effectif n'importe pas l'expérience utilisateur.

> Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

![stack](https://github.com/user-attachments/assets/730236f1-5570-44aa-a91c-3db04e92def8)

Chaque encart correspond à un conteneur Docker déployant le service indiqué, nommé identiquement sur le schéma et dans le fichier Compose. Ici, les différents services sont le reverse proxy (nginx), le frontend (nginx également), l'API (Flask), et la base de données (MySQL). Les nombres inscrits correspondent aux ports des serveurs (par exemple la db est contactée par l'API sur son port 3306, et l'API utilisera un port client).

Le reverse proxy permet de point d'entrée à l'utilisateur, en redirigeant les requêtes soit vers les fichiers statiques, soit vers l'API. Dans le cas où c'est Flask qui traite la requête, il peut au besoin aller consulter la base de données MySQL.

## Déploiement sur Swarm

> Documentez l'adaptation du service afin de le faire tourner sur Swarm. 

Afin de déployer la stack sur Docker Swarm, nous avons du effectuer quelques modifications au niveau de `build_push.sh` (le script d'automatisation de mise en ligne des images) et de `docker-compose.yaml`. Pour le shell script, nous avons changé le nom du repository Docker Hub pour indiquer le notre, `slyven/woodytoys`. L'ancienne version utilisait un repository par image, mais comme énoncé dans le [TP08](https://github.com/Sleeeee/t206-admin-II/wiki/TP08-%E2%80%90-Docker-Swarm-&-High-availibility#1--publier-une-image-docker-sur-docker-hub), nous utilisons un seul repository dont le tag varie selon l'image (et la version bien sûr). En ce qui concerne le fichier Compose, nous avons dû nous débarasser des instructions `build` car elles ne sont pas adaptées à Docker Swarm. Nous les avons remplacé par l'instruction `image: [image_name]` afin de récupérer les images depuis le repository. Nous avons également ajouté ces directives afin d'ajuster le nombre de répliques des services : 
```
deploy:
  mode: replicated
  replicas: 3
```
Une fois tout cela fonctionnel, nous avons déployé la stack grâce à la commande `docker stack deploy -c docker-compose.yaml woodytoys`.

> Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 

Lorsqu'on se rend sur le site web, il est visiblement très lent à charger, notamment par le chargement de la lourde image nommée `5mo.jpg`. Comme indiqué ci-dessous, elle met près de 20 secondes à être chargée entièrement : 
```
FINISHED --2025-05-06 07:38:49--
Total wall clock time: 19s
Downloaded: 2 files, 4.8M in 17s (298 KB/s)

real    0m19.245s
user    0m0.023s
sys    0m0.120s
```
Au niveau de l'utilisation, on remarque également des fonctionnalités très lentes (supposées très chargées), qui peuvent mettre jusqu'à 10 secondes pour des requêtes à une base de données.

> Documentez votre campagne de mesure

Afin de mesurer l'amélioration des performances, nous prendrons des mesures chiffrées grâce à la commande `time`, souvent combinée à `wget` nous permettant de télécharger le contenu du site ou de l'endpoint concerné. Ces mesures seront toujours effectuées depuis une de nos machines, et donc pas sur un VPS, ce qui risquerait de fausser les résultats. Selon l'optimisation testée, nous pourrons nous attarder sur l'un ou l'autre endpoint particulier de l'API.

#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 

Nous avons mesuré les temps de chargement du site avant et après le déploiement Docker Swarm respectivement, en exécutant `time wget -r www.m1-9.ephec-ti.be` depuis une machine externe aux serveurs :  
```
FINISHED --2025-05-06 07:38:49--
Total wall clock time: 19s
Downloaded: 2 files, 4.8M in 17s (298 KB/s)

real    0m19.245s
user    0m0.023s
sys    0m0.120s
```
```
FINISHED --2025-05-06 08:06:51--
Total wall clock time: 17s
Downloaded: 2 files, 4.8M in 16s (305 KB/s)

real    0m16.834s
user    0m0.010s
sys    0m0.058s
```
Nos résultats, 19 et 17 secondes, sont assez similaires dans les deux cas. C'est malheureusement un résultat attendu, car en effet, le fait de disposer de plusieurs serveurs permet une grande disponibilité, mais n'assure aucunement une amélioration de performance, car au final, c'est toujours un seul serveur qui traite la requête intégralement. 

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))

# 2. Mise en place d'une cache

> Documentez la mise en place du service Redis

Afin d'intégrer Redis à notre stack, nous pouvons commencer par ajouter un conteneur dédié au service en ajoutant ces lignes à `docker-compose.yaml` : 
```
redis:
  image: redis
  deploy:
    mode: replicated
    replicas: 3
```
Cela permet d'initialiser une base de données Redis sur les trois VPS pour une utilisation optimisée des données dont le calcul est lourd et l'utilisation fréquente. Ces caractéristiques correspondent notamment à notre requête `last_product`, dont nous allons démontrer l'ajout des résultats en cache. Pour réaliser cela, nous ajoutons `redis` au `requirements.txt` du conteneur Flask, et initialisons une connexion avec Redis dans le fichier main.py : 
```
r = redis.Redis(host='redis', port=6379, db=0)
```
À présent, il ne nous reste plus qu'à ajouter la logique correspondante : lors d'une requête, on commencera par vérifier si le dernier produit se trouve en cache : 
```
cached_data = r.get("last_product")
```
Si c'est le cas (`cached_data != None`), Flask renverra directement cette valeur. Sinon, il faudra exécuter la lourde requête MySQL. Une fois le résultat récupéré, on le place en cache pour une utilisation future : 
```
r.setex("last_product", 60, last_product)
```

> Documentez les mesures de performances obtenues après cette modification. 
> Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

# 3. CDN

> Documentez la mise en oeuvre du CDN dans le service Web
> Documentez les mesures de performances obtenues après cette modification. 
> Analysez les résultats obtenus.  
# 4. Database

> Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


> Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />