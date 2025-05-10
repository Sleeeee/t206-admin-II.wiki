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

> Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 

> Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?

> Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 

> Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

# 3. DNS Round robin

> Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

# 4. Pour aller plus loin

> Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys
