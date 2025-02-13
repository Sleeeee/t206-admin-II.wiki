Noms des auteurs : STAS Justin

Date de réalisation : 06/02/2025

## 1. Premier container

### 1.1. Hello World 

```
[justin@z13 ~]$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
e6590344b1a5: Pull complete
Digest: sha256:d715f14f9eca81473d9112df50457893aa4d099adeb4729f679006bf5ea12407
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

> Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Le Docker Engine a premièrement tenté de localiser la dernière version de l'image `hello-world` depuis laquelle créer le container. Comme elle n'était pas présent en local, elle a été récupérée en ligne. Une fois l'image récupérée, Docker a généré un container disposant du programme Hello World, qui est ensuite exécuté pour afficher un message dans le terminal.

### 1.2.  Observer un container

> Retrouvez les informations suivantes sur le container lancé précédemment : 

```
[justin@z13 ~]$ sudo docker container ls -a
CONTAINER ID   IMAGE         COMMAND    CREATED         STATUS                     PORTS     NAMES
f9ed06ebdc56   hello-world   "/hello"   9 minutes ago   Exited (0) 9 minutes ago             adoring_bartik
```

> Quel est son identifiant ? 

`f9ed06ebdc56`

> Quel est son nom ? 

`adoring_bartik`

> Quel est son état ? 

`Exited (0)`

> Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  

`hello-world`, l'image a été récupérée depuis Docker Hub

> Quelle commande le container a-t-il exécuté? 

`/hello`

> Si vous avez installé Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 

Sans objet

### 1.3. Les images

```
[justin@z13 ~]$ sudo docker image ls
REPOSITORY    TAG       IMAGE ID       CREATED       SIZE
hello-world   latest    74cc54e27dc4   2 weeks ago   10.1kB
```

> Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 

Cette commande liste les informations correspondant aux images de conteneurs, c'est-à-dire les templates permettant de créer un ou plusieurs conteneurs chacun, comme `adoring_bartik` observé précédemment

> Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  

Sans objet

> Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

`docker image rm 74cc54e27dc4`

## 2. Utiliser un container

### 2.1. Interagir avec un container

```
[justin@z13 ~]$ sudo docker run -it ubuntu bash
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
5a7813e071bf: Pull complete
Digest: sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782
Status: Downloaded newer image for ubuntu:latest
root@86ada5519e64:/#
```

> A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 

`t` permet d'ouvrir un terminal, et `i` conserve le `stdin` ouvert même s'il n'est pas attaché (mode interactif)

> Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 

`bash`

> Dans le container, quels sont les processus présents? Et leurs PIDs? 

```
root@86ada5519e64:/# ps -A
    PID TTY          TIME CMD
      1 pts/0    00:00:00 bash
     10 pts/0    00:00:00 ps
```
`bash`, PID 1 (et `ps`, PID 10 lors de l'exécution de la commande)

> Avec quel utilisateur êtes-vous loggé? 

`root`

> Votre container a-t'il accès à Internet?  Qui est son résolveur?

```
root@86ada5519e64:/# ping 1.1.1.1
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=56 time=29.2 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=56 time=44.1 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=56 time=35.4 ms
64 bytes from 1.1.1.1: icmp_seq=4 ttl=56 time=29.7 ms
^C
--- 1.1.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 29.232/34.598/44.088/5.984 ms
```
Le conteneur a bien accès a Internet comme démontré par les réponses d'échos ci-dessus (même si cela était déjà confirmé par l'installation du package `iputils-ping` qui n'était pas pré-installé)

```
root@86ada5519e64:/# cat /etc/resolv.conf
# Generated by Docker Engine.
# This file can be edited; Docker Engine will not make further changes once it
# has been modified.

nameserver 109.88.203.3
nameserver 62.197.111.140
search voo.be

# Based on host file: '/etc/resolv.conf' (legacy)
# Overrides: []
```
Deux résolveurs sont configurés : `109.88.203.3` et `62.197.111.140`

### 2.2. Inspecter un container

> Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

```
[justin@z13 ~]$ sudo docker inspect 86ada5519e64 | grep -i ip
...
"IPAddress": "172.17.0.2",
...
```

>  Votre container a-t'il des **ports** ouverts?  

```
[justin@z13 ~]$ sudo docker inspect 86ada5519e64 | grep -i port
...
"Ports": {},
...
```
Non, aucun port n'est ouvert

### 2.3. Faire tourner un service dans un container

```
[justin@z13 ~]$ sudo docker run --name web nginx
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
c29f5b76f736: Pull complete
e19db8451adb: Pull complete
24ff42a0d907: Pull complete
c558df217949: Pull complete
976e8f6b25dd: Pull complete
6c78b0ba1a32: Pull complete
84cade77a831: Pull complete
Digest: sha256:91734281c0ebfc6f1aea979cffeed5079cfe786228a71cc6f1f46a228cde6e34
Status: Downloaded newer image for nginx:latest
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2025/02/12 10:47:17 [notice] 1#1: using the "epoll" event method
2025/02/12 10:47:17 [notice] 1#1: nginx/1.27.4
2025/02/12 10:47:17 [notice] 1#1: built by gcc 12.2.0 (Debian 12.2.0-14)
2025/02/12 10:47:17 [notice] 1#1: OS: Linux 6.13.2-arch1-1
2025/02/12 10:47:17 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1024:524288
2025/02/12 10:47:17 [notice] 1#1: start worker processes
2025/02/12 10:47:17 [notice] 1#1: start worker process 29
2025/02/12 10:47:17 [notice] 1#1: start worker process 30
2025/02/12 10:47:17 [notice] 1#1: start worker process 31
2025/02/12 10:47:17 [notice] 1#1: start worker process 32
2025/02/12 10:47:17 [notice] 1#1: start worker process 33
2025/02/12 10:47:17 [notice] 1#1: start worker process 34
2025/02/12 10:47:17 [notice] 1#1: start worker process 35
2025/02/12 10:47:17 [notice] 1#1: start worker process 36
2025/02/12 10:47:17 [notice] 1#1: start worker process 37
2025/02/12 10:47:17 [notice] 1#1: start worker process 38
2025/02/12 10:47:17 [notice] 1#1: start worker process 39
2025/02/12 10:47:17 [notice] 1#1: start worker process 40
```

> Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 

```
[justin@z13 ~]$ sudo docker inspect web | grep -A 2 \"Ports\"
            "Ports": {
                "80/tcp": null
            },
```
Le port TCP 80 du conteneur est exposé, mais n'est cependant pas relié à un port de l'hôte. Pour y remédier nous démarrons le conteneur grâce à la commande `sudo docker run -p80:80 --name web nginx`. Nous pouvons observer ceci au niveau des ports : 
```
[justin@z13 ~]$ sudo docker inspect web | grep -A 7 \"PortBindings\"
            "PortBindings": {
                "80/tcp": [
                    {
                        "HostIp": "",
                        "HostPort": "80"
                    }
                ]
            },
```
Dans ce cas-ci, le port 80 du conteneur est effectivement mappé au port 80 du système hôte

## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

### 4.1. Démarrer un serveur Web Apache
Grâce à des recherches sur Internet, on trouve le nom de l'image Apache de base : `httpd`, que l'on peut récupérer localement : 
```
[justin@z13 ~]$ sudo docker pull httpd
Using default tag: latest
latest: Pulling from library/httpd
c29f5b76f736: Already exists
830a84f99cc8: Pull complete
4f4fb700ef54: Pull complete
a1a1b409f475: Pull complete
35b1ecb71608: Pull complete
80350326cd93: Pull complete
Digest: sha256:3195404327ecd95b2fa0a5d4eac1f2206bb12996fb2561393f91254759e422b9
Status: Downloaded newer image for httpd:latest
docker.io/library/httpd:latest
```
Ensuite, nous pouvons démarrer un conteneur et nous connecter en `http://localhost` : 
```
[justin@z13 ~]$ sudo docker run --name web -p80:80 --rm httpd
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.2. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.2. Set the 'ServerName' directive globally to suppress this message
[Thu Feb 13 13:03:56.843996 2025] [mpm_event:notice] [pid 1:tid 1] AH00489: Apache/2.4.63 (Unix) configured -- resuming normal operations
[Thu Feb 13 13:03:56.844123 2025] [core:notice] [pid 1:tid 1] AH00094: Command line: 'httpd -D FOREGROUND'
172.17.0.1 - - [13/Feb/2025:13:04:09 +0000] "GET / HTTP/1.1" 200 45
172.17.0.1 - - [13/Feb/2025:13:04:09 +0000] "GET /favicon.ico HTTP/1.1" 404 196
```

### 4.2. Lancer un résolveur Bind dans un container Docker

Commençons par récupérer l'image `ubuntu/bind9` depuis le Docker Hub grâce à la commande `docker pull`. Nous pouvons ensuite démarrer un conteneur avec la commande `sudo docker run --name dns -p 127.0.0.1:53:53/udp --rm ubuntu/bind9`. Cette dernière permet de mapper le port UDP 53 du conteneur à som holomogue sur l'interface de loopback de l'hôte.

Une fois le conteneur lancé, il est possible d'effectuer la commande `dig @127.0.0.1 www.google.com` depuis le système hôte. La commande se réfèrera au conteneur (tournant en localhost sur le port 53) pour la résolution du nom, et nous pourrons donc observer notammant la ligne `;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)` dans le résultat.

Pour transformer le conteneur en forwarder, nous pouvons modifier le fichier `/etc/bind/named.conf.default-zones` pour contenir ces instructions : 
```
zone "." {
	type forward;
        forwarders { 8.8.8.8; };
	forward only;
};
```
Il est ensuite possible de créer une nouvelle image grâce à `sudo docker build -t bind9 .`, et de lancer le conteneur à partir de cette image avec `sudo docker run --name dns -p 127.0.0.1:53:53/udp --rm bind9`.

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python
Commençons par copier le petit script Python dans un fichier `script.py`. Nous pouvons ensuite écrire ce contenu dans un Dockerfile : 
```
FROM python
COPY script.py /
CMD ["python", "script.py"]
```
Il est maintenant possible de créer une image avec `sudo docker build -t python-script .`, et de démarrer un conteneur : 
```
[justin@z13 python]$ sudo docker run python-script
Nous sommes le 2025-02-13 à 14:44:37.666604
```