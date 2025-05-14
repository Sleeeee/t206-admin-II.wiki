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

> Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

Pour intégrer RabbitMQ, nous commençons par ajouter un conteneur sur base de l'image officielle `rabbitmq`, et un second service `rabbit_worker`, qui ira récupérer l'image (dont la publication suivra) `slyven/woodytoys:rabbit_worker-1`, à notre Compose. Ces conteneurs disposent de variables d'environnement spécifiques à RabbitMQ, notamment l'utilisateur et son mot de passe. Il est maintenant nécessaire de créer un dossier pour le code source du worker. Nous avons simplement créé un fichier `main.py` qui contient la logique de création de commande (donc lien avec la base de données). Maintenant, il est nécessaire d'implémenter la connexion à la queue, avec la fonction suivante : 
```
def get_rabbitmq_channel():
    credentials = pika.PlainCredentials(rabbitmq_user, rabbitmq_pass)
    connection = pika.BlockingConnection(pika.ConnectionParameters(host=rabbitmq_host, credentials=credentials))
    channel = connection.channel()
    channel.queue_declare(queue='order_queue', durable=True)
    return channel
```
Le conteneur d'API sera chargé d'envoyer des messages comme ceci : 
```
order_message = {
        'order_id': order_id,
        'product': product
    }
channel = get_rabbitmq_channel()
channel.basic_publish(
  exchange='',
  routing_key='order_queue',
  body=json.dumps(order_message)
)
```
Les workers quant à eux, restent à l'écoute de la réception de messages et exécuteront la fonction de traitement de la commande correspondante en guise de callback : 
```
def callback(ch, method, properties, body):
    order_message = json.loads(body)
    order_id = order_message['order_id']
    order_product = order_message['product']
    print(f'Received order {order_id} for product {order_product}')
    process_order(order_id, order_product)

    print('Task completed!')
    ch.basic_ack(delivery_tag=method.delivery_tag)

def start_worker():
    channel = get_rabbitmq_channel()
    channel.basic_qos(prefetch_count=1)
    channel.basic_consume(queue='task_queue', on_message_callback=callback)

    print('Worker initialized. Waiting for tasks to be consumed')
    channel.start_consuming()
```
Nous n'avons plus qu'à créer un Dockerfile pour le worker, copier son code source et exécuter le script Python. Analysons maintenant le temps que la requête prend pour renvoyer une réponse : 
```
--2025-05-14 13:52:07--  http://www.m1-9.ephec-ti.be:8080/api/orders/do
Resolving www.m1-9.ephec-ti.be (www.m1-9.ephec-ti.be)... 54.36.183.174, 54.36.181.34, 54.36.182.6
Connecting to www.m1-9.ephec-ti.be (www.m1-9.ephec-ti.be)|54.36.183.174|:8080... connected.
HTTP request sent, awaiting response... 200 OK
Length: 91 [text/html]
Saving to: ‘do’

do                                                100%[===========================================================================================================>]      91  --.-KB/s    in 0s

2025-05-14 13:52:07 (7.03 MB/s) - ‘do’ saved [91/91]


real	0m0.117s
user	0m0.004s
sys	0m0.006s
```
La gestion en asynchrone de la tâche nous fait donc économiser de précieuses secondes dans le cadre d'un service surchargé.

# 3. API Gateway

> Documentez comment vous avez protégé votre API contre une utilisation abusive. 

Nous avons limité le nombre de requêtes par seconde pouvant être effectuées par une seule machine dans la configuration de notre reverse proxy. Pour cela, nous avons créé une zone (`gateway`) acceptant au maximum 3 requêtes par seconde (`rate=3r/s`) pour une même adresse IP (`$binary_remote_addr`) : 
```
limit_req_zone $binary_remote_addr zone=gateway:1m rate=3r/s;
```
Ensuite, il suffit de définir les différents services d'API comme faisant partie de la zone `gateway`, et d'envoyer un code d'erreur spécifique en cas de dépassement de limites, à savoir le `429 Too Many Requests` : 
```
limit_req zone=gateway;
limit_req_status 429;
```

> Expliquez votre procédure de validation de votre API Gateway.

Pour tester si le nombre de requêtes est effectivement limité à 3 par seconde, nous pouvons utiliser le programme cURL via bash afin d'envoyer des requêtes en boucle, et observer si le statut HTTP 429 apparait : 
```
for i in {1..30}; do curl -o /dev/null -s -w "%{http_code}\n" http://www.m1-9.ephec-ti.be:8080/api/ping; done
200
200
504
200
200
429
```
Ici nous avons demandé à cURL de se lancer en mode silencieux et d'afficher à l'écran uniquement le code HTTP reçu. Nous pouvons voir que la troisième requête a causé un timeout (504), ce qui n'était pas forcément attendu, mais peut être expliqué par les nombreuses limitations (supposées charge importante) imposées à nos services. Et après deux requêtes successives supplémentaires, nous obtenons notre erreur 429, renvoyée par le reverse proxy nginx, ce qui valide le fonctionnement de notre API Gateway.