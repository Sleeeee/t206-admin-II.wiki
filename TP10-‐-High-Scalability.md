# TP10 : High Scalability on Woodytoys

Noms des auteurs :  ARENS Benjamin, STAS Justin, VANDERMEULEN Arnaud
Date de réalisation : 08/05/25

# 1. Micro-services

> Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.

En partant de l'infrastructure existante, les modifications se sont portées sur l'API. Pour remplacer le conteneur monolithique utilisé précédemment, nous avons créé trois conteneurs Flask en divisant les différents endpoints de manière stratégique : les requêtes portant sur les produits (`api_products`), celles sur les commandes (`api_orders`), et les demandes diverses (`api_misc`). Notons ici qu'aucune requête traitée par `api_misc` n'interagit avec la base de données. De ce fait, il n'est pas nécessaire de relier ce conteneur à `db`. Voici une représentation logique de l'infrastructure à ce point donné : 

![scalability](https://github.com/user-attachments/assets/d4966985-9f8a-434e-a1f0-91acc07a159e)

> Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?

Afin d'effectuer cette division en micro-services, nous avons dû modifier le fichier Compose ainsi que des répertoires contenant chacun un Dockerfile adapté, afin de créer nos trois services distincts. Nous avons ensuite déplacé l'intégralité des fonctionnalités du code source Flask dans leur conteneur respectif, en s'assurant de placer uniquement le minimum nécessaire. 

> Qu'avez-vous changé dans votre configuration nginx? 

Une fois la division du code effectuée, nous avons configuré le reverse proxy pour qu'il redirige les requêtes vers le bon conteneur : 
```
location /api/products {
    proxy_pass http://api_products:5000;
    proxy_pass_request_headers on;
  }

  location ~ ^/api/orders {
    proxy_pass http://api_orders:5000;
  }

  location /api {
    proxy_pass http://api_misc:5000;
  }
```
Ces modifications permettent d'aiguiller les requêtes à travers le réseau de conteneurs. On remarque également que si une requête à `/api` ne correspond pas aux deux premiers patterns, elle sera automatiquement redirigée vers `api_misc` en guise de fallback.

# 2. Communication Asynchrone

> Expliquez comment vous avez mis en place votre messagerie RabbitMQ. Qui émet les messages? Que contiennent-ils? Qui les reçoit? N'hésitez pas à illustrer vos explications par un schéma. 

L'implémentation d'un message broker dans notre infrastructure est assez rudimentaire. Nous disposerons d'un seul conteneur Flask comme émetteur de messages dans la file, d'un conteneur RabbitMQ pour la gestion de la file, et de plusieurs workers (basés sur une image Python) qui auront pour but de récupérer les messages et d'effectuer la tâche nécessaire.

Nous avons mis en pratique une seule tâche, à savoir la création de commandes (`/api/orders/do`). L'unique émetteur de messages sera donc le conteneur `api_orders`, qui enverra les paramètres nécessaires à la création de commandes : l'ID de commande ainsi que le produit concerné. Voici un schéma de cette architecture : 

![scalability](https://github.com/user-attachments/assets/4a12f2fb-a5c1-4131-aadd-e7ae7c1d3945)

Pour intégrer RabbitMQ, nous commençons par ajouter un conteneur sur base de l'image officielle `rabbitmq` à notre Compose.

> Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

# 3. API Gateway

 > Documentez comment vous avez protégé votre API contre une utilisation abusive. 
 > Expliquez votre procédure de validation de votre API Gateway. 
 