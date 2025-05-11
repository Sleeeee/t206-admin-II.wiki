# TP8 :  Docker Swarm & High availability

Noms des auteurs : ARENS Benjamin, STAS Justin, VANDERMEULEN Arnaud

Date de réalisation : 08/05/25

# 1.  Publier une image Docker sur Docker Hub

> Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement.

Sur base d'un simple Dockerfile nginx du nom de `slyven/woodytoys:nginx-0.1`, comprenant une page web statique, nous avons construit et démarré un conteneur. Une fois son comportement validé, nous avons utilisé l'utilitaire `docker push slyven/woodytoys:nginx-0.1` afin de publier l'image sur notre repository Docker Hub. (notons ici qu'un seul repository contiendra l'ensemble des images par souci de facilité). Une fois l'image en ligne, il suffit d'utiliser `docker pull` afin de récupérer l'image depuis une autre machine et d'en créer un conteneur que nous lancerons pour s'assurer que tout fonctionne comme prévu.

# 2. Mise en place de votre Swarm

> Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  

Après avoir initialisé le cluster avec `docker swarm init`, nous avons partagé le token et intégré les deux VPS restants à l'infrastructure. Comme il est conseillé pour le bon fonctionnement du Swarm, d'avoir au moins trois managers, nous avons promu les deux nodes manquantes grâce à `docker node promote <id>`. Voici l'état des nodes après promotion : 

```
ID                            HOSTNAME    STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
ujsfnb7xnz5d7fpm6zpjny0vl     VPSarnaud   Ready     Active         Reachable        28.0.1
i5i9rcrn00yb7mo7k7r5htigt     benvps      Ready     Active         Reachable        28.1.1
obteu6wm85d6osb4avpoqms6o *   m19-j       Ready     Active         Leader           28.0.2
```

## Réponses aux questions

> Comment changer le type d'un node? 

Les commandes permettant de faire alterner le statut d'une node entre manager et worker sont `docker node promote` et `docker node demote`.

> Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 

Afficher le menu d'aide des nodes se fait par l'exécution de `docker node --help`. Voici le résultat disponible à l'écran : 
```
Usage:  docker node COMMAND

Manage Swarm nodes

Commands:
  demote      Demote one or more nodes from manager in the swarm
  inspect     Display detailed information on one or more nodes
  ls          List nodes in the swarm
  promote     Promote one or more nodes to manager in the swarm
  ps          List tasks running on one or more nodes, defaults to current node
  rm          Remove one or more nodes from the swarm
  update      Update a node
```
Toutes ces commandes pourraient nous être utiles, en particulier `inspect` permettant d'obtenir des détails particuliers sur la node, ou bien `ps` qui pourra nous informer du statut des services sur cette node.

> Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?

Notre service a été créé avec `docker service create --name nginx -p 8080:80 --replicas 3 slyven/woodytoys:nginx-0.1` .Nous pouvons observer son état grâce à la commande `docker service ps nginx` : 
```
ID             NAME      IMAGE                        NODE        DESIRED STATE   CURRENT STATE            ERROR     PORTS
o0et6dzzivig   nginx.1   slyven/woodytoys:nginx-0.1   VPSarnaud   Running         Running 25 seconds ago
rc5818vgn4m5   nginx.2   slyven/woodytoys:nginx-0.1   benvps      Running         Running 25 seconds ago
ntfawrat3810   nginx.3   slyven/woodytoys:nginx-0.1   m19-j       Running         Running 25 seconds ago
```

> Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ?

Le port est ouvert sur tous les VPS qui déploient effectivement le service. Dans ce cas-ci, nos trois VPS ont le port ouvert car chacun fait tourner une réplique du service.

> Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

Pour simuler l'arrêt d'une node, nous utilisons la commande `docker node update --availability drain m19-j`. En effectuant une seconde fois `docker service ps nginx`, nous observons qu'une node a automatiquement repris la main en déployant une seconde instance du service : 
```
ID             NAME          IMAGE                        NODE        DESIRED STATE   CURRENT STATE           ERROR     PORTS
o0et6dzzivig   nginx.1       slyven/woodytoys:nginx-0.1   VPSarnaud   Running         Running 8 minutes ago
rc5818vgn4m5   nginx.2       slyven/woodytoys:nginx-0.1   benvps      Running         Running 8 minutes ago
iz877kis60eh   nginx.3       slyven/woodytoys:nginx-0.1   benvps      Running         Running 1 second ago
ntfawrat3810    \_ nginx.3   slyven/woodytoys:nginx-0.1   m19-j       Shutdown        Shutdown 1 second ago
```

Si nous réduisons le nombre de répliques à 1 avec `docker service update nginx --replicas 1`, et puis que nous drainons la node faisant tourner le service, nous observons encore une fois qu'un autre VPS a pris le relai en déployant lui-même ce service : 
```
ID             NAME          IMAGE                        NODE        DESIRED STATE   CURRENT STATE            ERROR     PORTS
f092avpqijw0   nginx.1       slyven/woodytoys:nginx-0.1   benvps      Running         Running 6 seconds ago
o0et6dzzivig    \_ nginx.1   slyven/woodytoys:nginx-0.1   VPSarnaud   Shutdown        Shutdown 6 seconds ago
```

# 3. DNS Round robin

> Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

Pour implémenter le DNS en round-robin, nous avons simplement modifié le fichier de zone de bind9 en indiquant les adresses IP de nos trois VPS au nom `www.m1-9.ephec-ti.be` : 
```
www	150	IN	A	54.36.181.34
www	150	IN	A	54.36.182.6
www	150	IN	A	54.36.183.174
```
Pour valider le fonctionnement du round-robin, on peut dans un premier temps s'assurer que les trois adresses IP sont retournées en exécutant un dig : 
```
;; QUESTION SECTION:
;www.m1-9.ephec-ti.be.		IN	A

;; ANSWER SECTION:
www.m1-9.ephec-ti.be.	150	IN	A	54.36.182.6
www.m1-9.ephec-ti.be.	150	IN	A	54.36.181.34
www.m1-9.ephec-ti.be.	150	IN	A	54.36.183.174
```
Pour s'assurer que les adresses sont retournées chacune tour à tour, nous pouvons envoyer des pings successifs au nom de domaine, et vérifier que l'adresse demandée soit différente à chaque fois (il peut être nécessaire d'attendre quelques secondes entre chaque requête) : 
```
[justin@z13 ~]$ ping www.m1-9.ephec-ti.be
PING www.m1-9.ephec-ti.be (54.36.182.6) 56(84) bytes of data.
64 bytes from vps-fd59ded6.vps.ovh.net (54.36.182.6): icmp_seq=1 ttl=49 time=1060 ms
64 bytes from vps-fd59ded6.vps.ovh.net (54.36.182.6): icmp_seq=2 ttl=49 time=51.2 ms
64 bytes from vps-fd59ded6.vps.ovh.net (54.36.182.6): icmp_seq=3 ttl=49 time=1621 ms
64 bytes from vps-fd59ded6.vps.ovh.net (54.36.182.6): icmp_seq=4 ttl=49 time=575 ms
[justin@z13 ~]$ ping www.m1-9.ephec-ti.be
PING www.m1-9.ephec-ti.be (54.36.183.174) 56(84) bytes of data.
64 bytes from vps-33a30cda.vps.ovh.net (54.36.183.174): icmp_seq=1 ttl=48 time=267 ms
64 bytes from vps-33a30cda.vps.ovh.net (54.36.183.174): icmp_seq=2 ttl=48 time=1056 ms
64 bytes from vps-33a30cda.vps.ovh.net (54.36.183.174): icmp_seq=3 ttl=48 time=1030 ms
64 bytes from vps-33a30cda.vps.ovh.net (54.36.183.174): icmp_seq=4 ttl=48 time=2033 ms
[justin@z13 ~]$ ping www.m1-9.ephec-ti.be
PING www.m1-9.ephec-ti.be (54.36.181.34) 56(84) bytes of data.
64 bytes from 54.36.181.34: icmp_seq=1 ttl=48 time=2078 ms
64 bytes from 54.36.181.34: icmp_seq=2 ttl=48 time=2056 ms
64 bytes from 54.36.181.34: icmp_seq=3 ttl=48 time=1546 ms
64 bytes from 54.36.181.34: icmp_seq=4 ttl=48 time=544 ms
```
Comme démontré ci-dessus, chaque adresse répond effectivement tour à tour comme attendu.

# 4. Pour aller plus loin

> Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys
