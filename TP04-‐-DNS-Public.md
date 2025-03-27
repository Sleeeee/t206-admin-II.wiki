# TP4 : Mise en place et sécurisation du DNS public

Noms des auteurs :  ARENS Benjamin, STAS Justin, VANDERMEULEN Arnaud

Date de réalisation : 13/03/2025

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  
```
.
├── services
│   ├── bind
│   │   └── ...
│   └── compose.yaml
```
Nous disposons d'un dossier `services` dans le Home Directory de l'utilisateur `user` (`/home/user`). Chaque sous-dossier de `services` sera destiné à contenir les fichiers de configuration employés pour construire le conteneur correspondant.

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

Le repository aura la même structure que notre dossier `services` sur le disque du VPS. Cela nous permettra de travailler plus simplement avec git et GitHub. Le wiki contiendra une page par TP.

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 

Nous avons décidé d'employer un Bind Mount, reliant le dossier `./services/bind` du VPS au dossier `/etc/bind` du conteneur.

### Nom de domaine 

`m1-9.ephec-ti.be.`

## 1.2. Mise en place du serveur autoritaire

### 1.2.0 Initialisation du conteneur
Lors du lancement du conteneur, nous observons l'erreur suivante : 
```
Error response from daemon: driver failed programming external connectivity on endpoint bind (986bd7998844cae8cdb21b932aeb72b18e00c300565d2ee569c27d26a9973538): failed to bind host port for 0.0.0.0:53:172.18.0.2:53/tcp: address already in use
```
Cette erreur nous laisse croire qu'un service est déjà à l'écoute sur le port 53. Avec quelques recherches, nous identifions le service en question : `systemd-resolved`. Pour résoudre le conflit, il nous suffit d'arrêter le service et de le désactiver pour les boots futurs : 
```
sudo systemctl disable systemd-resolved.service
sudo systemctl stop systemd-resolved.service
```
Après un redémarrage du VPS, nous pouvons à présent démarrer le conteneur sans erreur.

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.

Dans la réponse retournée par `dig`, nous observons la ligne `SERVER: ::1#53(localhost) (UDP)`. Ceci indique que le serveur ayant récupéré la réponse est bien la machine locale elle-même. Nous pouvons en déduire que le conteneur fait initialement office de résolveur.

### 1.2.2. Configuration du mode autoritaire 

> Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 

- Interdiction de la récursion et de la mise en cache : `recursion no;` et `allow-query-cache { none; };`
- Requêtes acceptées depuis tout l’Internet : `allow-query { any; };`
- Définition du serveur en tant que maître de la zone, en lui indiquant le fichier de zone à utiliser : `type master;` pour indiquer qu'il est autoritaire sur la zone, `file "/etc/bind/m1-9.zone";` pour indiquer le fichier de zone, et `allow-transfer { none; };` pour empêcher les transferts de zones.

> Pourquoi interdit-on la récursion ? 

Le serveur n'est pas destiné à être un résolveur, ce n'est pas son rôle de répondre aux requêtes récursives.

> Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  

La configuration du zone DNS n'est pas obligatoire mais la côté intéressant est que les professeurs puissent faire une requête reverse DNS pour vérifier rapidement à quel groupe est tel VPS 


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

```named.conf```
```
http local {
        endpoints { "/dns-query"; };
};

options {
        directory "/var/cache/bind";
    version "not currently available";
    allow-query { any; };
    allow-query-cache { none; };
    recursion no;
};

zone "m1-9.ephec-ti.be." {
    type master;
    file "/etc/bind/m1-9.zone";
    allow-transfer {
        none;
    };
};
```

```m1-9.zone```
```
$ORIGIN m1-9.ephec-ti.be.
$TTL 86400

@    IN    SOA    ns    admin.m1-9.ephec-ti.be (
                2025032001 ; serial
                21600 ; refresh
                3600 ; retry
                604800 ; expire
                86400 ; min TTL
)
    IN    NS    ns
ns    IN    A    54.36.181.34
www    IN    A    54.36.181.34
```

### bilan de la validation  
> Quelles commandes avez-vous utilisées? 

``` dig @localhost google.com ```
```
;; WARNING: recursion requested but not available
```

```dig @localhost www.m1-9.ephec-ti.be ```
```
;; ANSWER SECTION:
www.m1-9.ephec-ti.be.    86400    IN    A    54.36.181.34
```
Notre serveur DNS fait office de name server autoritaire pour le domaine de notre VPS par contre il ne fait donc pas office de résolveur et ne nous permet pas de faire des requêtes DNS en dehors de notre zone.  
 
> Comment avez-vous configuré les logs ? Y avez-vous bien accès ?
 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

Nous avons fait le choix de mettre en place un docker compose.

voici le fichier dockerfile et le compose.yaml

```
DockerFile
```
```
FROM ubuntu/bind9:latest

COPY named.conf /etc/bind/named.conf
COPY m1-9.zone /etc/bind/m1-9.zone

RUN chown -R bind:bind /etc/bind/
RUN mkdir -p /var/cache/bind
RUN chown -R bind:bind /var/cache/bind

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

```
Compose.yaml
```
```
services:
  bind:
    build:
      context: ./bind
      dockerfile: Dockerfile
    container_name: bind
    ports:
      - "53:53/udp"
      - "53:53/tcp"
    volumes:
      - bind_cache:/var/cache/bind

volumes:
  bind_cache:
```
Pour valider le bon fonctionnement, nous avons lancé le docker compose up qui s'est boot sans soucis, puis nous avons effectué les commandes :

´´´dig @localhost google.com´´´

```dig @localhost www.m1-9.ephec-ti.be````

Pour vérifier que les requêtes renvoient encore les mêmes réponses attendues, et ce fut un succès 


## 1.3. Délégation de la zone

> Indiquez ici les deux Resource Records à transférer à la zone parente

```
m1-9      IN  NS  ns.m1-9.ephec-ti.be.
ns.m1-9   IN  A  54.36.181.34
```

- Montrez via des screenshots que la délégation fonctionne.  

Pour vérifier le fonctionnement de la délégation nous effectuons un :

`dig @ns110.ovh.net www.m1-9.ephec-ti.be`

qui nous donne : 

```
; <<>> DiG 9.20.7 <<>> @ns110.ovh.net www.m1-9.ephec-ti.be
; (2 servers found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 6302
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 0f4dd53bcdc538b50100000067dd315502ad72f8a2497084 (good)
;; QUESTION SECTION:
;www.m1-9.ephec-ti.be.        IN    A

;; AUTHORITY SECTION:
m1-9.ephec-ti.be.    3600    IN    NS    ns.m1-9.ephec-ti.be.

;; ADDITIONAL SECTION:
ns.m1-9.ephec-ti.be.    3600    IN    A    54.36.181.34

;; Query time: 19 msec
;; SERVER: 213.251.128.154#53(ns110.ovh.net) (UDP)
;; WHEN: Fri Mar 21 10:33:05 CET 2025
;; MSG SIZE  rcvd: 110
```

## 1.4. Validation du serveur autoritaire

> Indiquez le screenshot avec l'état de validation Zonemaster

![image](https://github.com/user-attachments/assets/dfe917f4-0b02-4988-96dc-561778c0394f)

![image](https://github.com/user-attachments/assets/5cbe3459-c156-4cec-80ba-dd2a1a4c7a96)

- expliquer chaque test

    - Test système : 
       Vérification de version du zonemaster engine
    - Test basique : 
       Teste que le domaine a bien un domaine parent et un name server fonctionnel
    - Test adresse : 
       Check les entrées reverse DNS et vérifie que les adresses de name server sont bien routables
    - Test connectivité : 
       Confirmer que la connexion avec les name server se font bien
    - Test de consistance :
       Vérifier la syntaxe et l'intégrité des Ressource Record et autres données
    - Test DNSSEC : 
       Valide la bonne mise en place du DNSSEC, en vérifiant les signatures, NSEC et différentes clés
       Le point du DS n'est pas bon car la gestion des records DS n'est pas prise en charge pas la zone parente.
    - Test de délégation : 
       Vérifie la bonne mise en place de la délégation à notre name server autoritaire.
    - Test NameServer : 
       Checking général du NS, vérifie la version du software.
    - Test de Syntaxe :
       Vérification précise de la syntaxe à chaque niveau, nom de domaine, RNAME, MNAME.
    - Test de zone : 
       Checking des paramètres , refresh, retry, expire, minimum, maximum, du SOA  

- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

> Documentez les modifications effectuées

Pour cela, nous avons effectué une modification dans le fichier de configuration du DNS en rajoutant ces deux lignes

```
inline-signing yes;
dnssec-policy default;
```
> Après redémarrage de votre serveur, quels changements observez-vous? 

Après avoir redémarré, nous pouvons constater que de multiples logs en lien avec la sécurité, parlant de signature, sont apparues notamment ces logs là :

```
managed-keys-zone: Initializing automatic trust anchor management for zone '.'; DNSKEY ID 20326 is now trusted, waiving the normal 30-day waiting period.
managed-keys-zone: Initializing automatic trust anchor management for zone '.'; DNSKEY ID 38696 is now trusted, waiving the normal 30-day waiting period.
```

De plus, en faisant cette commande : 

```dig +dnssec @localhost www.m1-9.ephec-ti.be```

La réponse renvoyée est : 

```
;; ANSWER SECTION:
www.m1-9.ephec-ti.be.    86400    IN    A    54.36.181.34
www.m1-9.ephec-ti.be.    86400    IN    RRSIG    A 13 4 86400 20250404063740 20250321065459 15938 m1-9.ephec-ti.be. /f5gF0y8RZUTsstzAMFLbAe0QhHTgGbfY914NWn6RZNjdz4GES7nRpVO Hnn70mWLPXDIoPjOfIs1TGgll5HwmQ==`
```

## 2.2. Validation de la clé publique via la zone parente

> Documentez la procédure de création du record DS

Afin de pouvoir commencer la création du record DS, il nous fallait trouver la KSK.

`ls /var/cache/bind`

```
Km1-9.ephec-ti.be.+013+15938.key      Km1-9.ephec-ti.be.+013+15938.state  managed-keys.bind.jnl
Km1-9.ephec-ti.be.+013+15938.private  managed-keys.bind
```

Ensuite nous générons le record DS grâce à cette commande : 

```
dnssec-dsfromkey /var/cache/bind/Km1-9.ephec-ti.be.+013+15938.key
```

Ce qui nous donne :

```
m1-9.ephec-ti.be. IN DS 15938 13 2 161A7BC7ACE1BDBF4865F66D4F43E0AE6E6D769B3D69F8AD3BB0FE67C05FCF21
```

## 2.3. Tester la sécurisation d'une zone DNS

>Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 

Avec les sites https://dnssec-analyzer.verisignlabs.com/ et https://dnsviz.net/d/m1-9.ephec-ti.be/dnssec/

Nous pouvons voir sur les screenshots suivant que tout le DNSSEC est en place sur notre sous-domaine m1-9.ephec-ti.be à part le hash DS depuis la zone parente, ce qui est prévu.

```https://dnssec-analyzer.verisignlabs.com/m1-9.ephec-ti.be```

![image](https://github.com/user-attachments/assets/2842be3f-780b-431d-875f-586eeb5831ae)


```https://dnsviz.net/d/m1-9.ephec-ti.be/dnssec/```

![m1-9 ephec-ti be-2025-03-27-13_12_59-UTC](https://github.com/user-attachments/assets/7b95db66-773d-431d-b86f-637f9f4bb7d7)

Ensuite,

Grâce au 

```dig m1-9.ephec-ti.be +dnssec```

Nous obtenons ce magnifique RRSIG qui nous confirme bien que le DNSSEC est en place.

![image](https://github.com/user-attachments/assets/b48607b8-9f30-48f2-a359-a69bd629898a)

Et la commande 

```dig DNSKEY m1-9.ephec-ti.be +short```

Nous permet de récupérer la clé publique du DNS :

```257 3 13 Ld8aDKPvwwTV2h915OiRmIYREY3ObUJi//wpmHHUXxC1Ly7hexcxZlE4 nyPhhD4Wxj6kD3UO6pTgfcsgH+dvEA==```

## 2.4. Configurer un résolveur pour valider le DNSSEC

>Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

Il s'agit de l'instruction :

```dnssec-validation```

qui spécifie si le résolveur doit valider les signatures ou non.

Il existe la commande : 

```trusted-keys````

Avec laquelle on peut spécifier les clés de confiance à Bind.

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  
