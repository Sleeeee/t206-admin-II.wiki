# TP6 : Sécurisation du service web public

Noms des auteurs :  ARENS Benjamin, STAS Justin, VANDERMEULEN Arnaud
Date de réalisation : 27/03/2025

# 2. Sécurisation serveur

- Les mises à jour logicielles sont effectuées chaque semaine avec `sudo apt update && sudo apt upgrade`.
- Les images des conteneurs sont désormais tirées de versions fixes, et non plus `latest`
- Un `nmap` de notre réseau n'expose que les ports 53 (DNS) et 80 (HTTP) :
```
Starting Nmap 7.93 ( https://nmap.org ) at 2025-03-24 18:49 UTC
Nmap scan report for www.m1-9.ephec-ti.be (54.36.181.34)
Host is up (0.00018s latency).
rDNS record for 54.36.181.34: vps-8fa5d838.vps.ovh.net
Not shown: 998 closed tcp ports (conn-refused)
PORT   STATE SERVICE
53/tcp open  domain
80/tcp open  http

Nmap done: 1 IP address (1 host up) scanned in 0.13 seconds
```

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.

Des réseaux Docker ont été créés pour isoler la base de données, de façon à ce qu'elle ne soit disponible que depuis le backend PHP : le réseau `dmz` relie le conteneur `nginx` au conteneur `php`, et le réseau `db_net` relie le conteneur `php` au conteneur `mariadb`.

- Etablissez une procédure de validation de l'isolation de la base de données.  

Voici le résultat de la commande `ping` exécutée depuis le conteneur `nginx` : 
```
# ping php
PING php (172.22.0.3) 56(84) bytes of data.
64 bytes from php.web_dmz (172.22.0.3): icmp_seq=1 ttl=64 time=0.176 ms
64 bytes from php.web_dmz (172.22.0.3): icmp_seq=2 ttl=64 time=0.157 ms
64 bytes from php.web_dmz (172.22.0.3): icmp_seq=3 ttl=64 time=0.080 ms
64 bytes from php.web_dmz (172.22.0.3): icmp_seq=4 ttl=64 time=0.115 ms
^C
--- php ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3051ms
rtt min/avg/max/mdev = 0.080/0.132/0.176/0.037 ms
# ping mariadb
ping: mariadb: Name or service not known
# ping 172.21.0.2
PING 172.21.0.2 (172.21.0.2) 56(84) bytes of data.
^C
--- 172.21.0.2 ping statistics ---
11 packets transmitted, 0 received, 100% packet loss, time 10238ms
```
Nous essayons ici de contacter la base de données par le nom du conteneur et son adresse IP, sans succès, ce qui prouve bien l'isolation de la base de données.

## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées

Un utilisateur non privilégié a été créé dans la base de données, et lui donnant le minimum de privilèges nécessaires, à savoir le droit d'effectuer des `SELECT` sur la base de données `woodytoys`. Nous avons également modifié le fichier `.env.db` pour employer cet utilisateur non privilégié pour les requêtes provenant du web.

- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 
## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 

Pour assurer la persistence des données de la base de données au delà du conteneur, nous avons ajouté un volume Docker nommé `mariadb_data` à la configuration Docker Compose, lié au répertoire `/var/lib/mysql` du conteneur. Nous avons également utilisé la commande `mariadb-dump` pour effectuer un backup des données.

## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

La commande `docker logs mariadb` nous permet de consulter l'ensemble des logs relatifs au conteneur `mariadb`.

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  

```
-----BEGIN CERTIFICATE REQUEST-----
MIIE7zCCAtcCAQAwgakxCzAJBgNVBAYTAkJFMRcwFQYDVQQIDA5CcmFiYW50LVdh
bGxvbjEZMBcGA1UEBwwQTG91dmFpbi1MYS1OZXV2ZTEOMAwGA1UECgwFRVBIRUMx
CzAJBgNVBAsMAlRJMR4wHAYDVQQDDBV3d3cubTEtOS5lcGhlYy10aS5iZS4xKTAn
BgkqhkiG9w0BCQEWGkhFMjAyMzk0QHN0dWRlbnRzLmVwaGVjLmJlMIICIjANBgkq
hkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAnrTW2Ssx8owZM/dK2+jhldnj/4N0AkqO
67j/3V4hx6oml+iJboIsqRdu5NIoivaYSw2espG+sPycvR2swaoGCUnqMbjslTFs
IST/+KknacXvpWMv+woR1pj6BTyZ1li8C2rzJujiJOQRYM+GVyHNOEA6d+OgiuCU
lGk0hxEJzkQ5hkrPWM+JvKRlPac1sy94SqaPlgWHCD8vZPkQ5EYlHYkobfaLKXrX
nUMuyfV6m41gix3KDjuh8s4ELGCoatJ6xP2bKeMueC4LjVMSYphjb22kqNrcZMzt
3jEOrm5n7bjlSAte8vvTogxSlIlwbgs9GdHm32gnBwS/kmBoxLnTRO6ARWLufPBe
B2T61XKzgyft4Gef6kV/drbk9Fyxawoo5cMLMU8lXES5DvQDzppT2dEG9w0ikME3
uKC9yrfEJCLHsbC9D1RfNZnBdi9i/FVdsG/nkqIIvtMm75cIitU+N5q8KLK0F7iC
ACmbD3ej0eiummrGeLtWCpceyRWujJTXJ479BUNOQQHPyOsgsKFIC/flWSUMlxvR
zgmHxh31kfsk3R+psrUdjQwTY4dOKMnUd8p3s0cXdIYt0V+GsVZmMzXA3L3aav4d
qG6d9WGeYk7pDn/kdjS9sgxX2lDB8wFEq5kx5RyYplSWCY4jEVm8B9ngMvHImQhp
wujRua+TDoECAwEAAaAAMA0GCSqGSIb3DQEBCwUAA4ICAQBw8NkngHgXGb/7src8
XICz3t/DfHWnQ98/6hr4UGa/B89NJhEXO0Gq5ZRmvUe35lKtwezMiUf/4eRg/RjE
I0hSTKurOFX09zcL5BDqJfDzR4cQKvUGEQ/L0fvg9mYBnz/3MSwJvVCioHqx5R0f
AyJ5NyS2OK4M/gZgO0rPNo/qA9hbDS1VZxGtkzrSQrijOaAUjeqCNizfu/+DO/B3
r5B1Nxdui3WmB4hSMiB3MNC0Ec3nK9IzO9q3Ov/5oO4Gz8/pTvIzULbKO8ob6H5l
Q1msxMWO+Nbg+h1PoW4Ie31EjraVPw5O5usof/BZlO44at23HH8o+0Gv6MiLpEtM
6VPpcosjzgNyb/L2B0cz37MarnlgsYE50hj3JZDwfcNjKgrjbeO7MyCGUo/2Bspu
Aipe9RI0ikQqSfVplEy+dEFEHI/AOa+gtdqeZjYWc5MzWM+yld2S3ZJO0c71zLh7
ZMKgjKKmw995Cp12QmUUDt63QkILoCWrcFvbs2uY4XdqxhPElEyNhlLdNNLO2pjl
ccq7TwIXb/NPg/6P2upGQqf6oY3raJuF6Y5THCHywIGgLQ8T0AVWfo2UUNhGPv+3
NTK2whboYMHh9Z+zISFc2r39yziLmku+Mg/RtLvCROYCUbKZJfL6SJJ0zoXcmpsa
HEzOc141AXQ19W//psdQrqJgow==
-----END CERTIFICATE REQUEST-----
```

> Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.

Il avertit du fait que le certificat n'est pas digne de confiance, car l'autorité ayant signé le certificat est le même serveur qui expose ses services web. Cette "autorité" n'est pas vérifiée.

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisis qu'elle est fonctionnelle.

```
http {
    server {
        listen 80;
        server_name www.m1-9.ephec-ti.be;
        return 301 https://www.m1-9.ephec-ti.be;
    }
    server {
        listen 443 ssl;
        ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
        ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
        server_name www.m1-9.ephec-ti.be;
        index index.html;
        root /var/www/html/www;
        location ~* \.php$ {
                fastcgi_pass php:9000;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
}
```

![20250327_14h57m39s_grim](https://github.com/user-attachments/assets/09fb7fc8-6902-48a8-a025-59af2959737d)

## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.

Après avoir installé `certbot` et ses dépendances, nous pouvons obtenir le certificat simplement avec la commande `certbot --nginx -d www.m1-9.ephec-ti.be`.

>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?

Il est possible de retrouver les challenges ACME, en filtrant le contenu du fichier de logs grâce à la commande `cat /var/log/letsencrypt/letsencrypt.log | grep -i --after 20 challenges`. Voici le résultat : 
```
"challenges": [
    {
      "type": "http-01",
      "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2301840216/495171541166/N5Sixg",
      "status": "pending",
      "token": "_mR60CKY6iZeteowXtb9H8e7zZGf1QVMOCPD8eeDtZ4"
    },
    {
      "type": "tls-alpn-01",
      "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2301840216/495171541166/dZU0aw",
      "status": "pending",
      "token": "_mR60CKY6iZeteowXtb9H8e7zZGf1QVMOCPD8eeDtZ4"
    },
    {
      "type": "dns-01",
      "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2301840216/495171541166/fTO-iQ",
      "status": "pending",
      "token": "_mR60CKY6iZeteowXtb9H8e7zZGf1QVMOCPD8eeDtZ4"
    }
  ]
```

>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 

Les certificats sont maintenant gérés par `certbot`. Nous pouvons observer les lignes suivantes : 

```
ssl_certificate /etc/letsencrypt/live/www.m1-9.ephec-ti.be/fullchain.pem; # managed by Certbot
ssl_certificate_key /etc/letsencrypt/live/www.m1-9.ephec-ti.be/privkey.pem; # managed by Certbot
```

>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur

![20250327_15h12m43s_grim](https://github.com/user-attachments/assets/ba91a98e-3fc7-4c9e-bc5d-5fcc1e80ee06)

>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA.
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 

Le Virtual Host `blog` n'est pas certifié HTTPS. Nous pouvons remédier à cela soit en générant un second certificat pour le nom `blog`, ou bien en générant un certificat wildcard qui permettra d'authentifier l'ensemble du domaine.

## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots).

Afin d'obtenir le certificat wildcard, nous exécutons la commande `certbot certonly --manual --preferred-challenges=dns --email \jstasjustin@gmail.com --agree-tos -d \*.m1-9.ephec-ti.be`. `certbot` nous demande alors d'introduire un Resource Record TXT dans la zone correspondante. Pour valider ce challenge, il suffit d'aller modifier le fichier de zone du conteneur `bind`. Avant de confirmer, il est intéressant de vérifier si le record est bien disponible depuis l'extérieur. Nous effectuons donc `dig _acme-challenge.m1-9.ephec-ti.be TXT`, qui nous renverra le RR correspondant : `_acme-challenge.m1-9.ephec-ti.be. 86400	IN TXT	"S-UlgTFnOxLwVzUd6ux8v7iXSVRO6sGaRcU0mrxAe5E"`. Nous pouvons à présent valider le challenge, et `certbot` nous renvoie une réponse positive : 

```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/m1-9.ephec-ti.be/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/m1-9.ephec-ti.be/privkey.pem
This certificate expires on 2025-06-25.
These files will be updated when the certificate renews.
```

Nous pouvons à présent vérifier la validité du certificat grâce à la commande `openssl x509 -noout -text -in /etc/letsencrypt/live/m1-9.ephec-ti.be/fullchain.pem`. Il a effectivement été signé par l'aurorité Let's Encrypt pour l'ensemble du domain m1-9.ephec-ti.be, comme visible ci-dessous : 

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            05:7e:c2:c5:5f:1a:10:10:b3:34:7e:a8:9f:65:ad:85:54:63
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: C = US, O = Let's Encrypt, CN = E6
        Validity
            Not Before: Mar 27 15:25:13 2025 GMT
            Not After : Jun 25 15:25:12 2025 GMT
        Subject: CN = *.m1-9.ephec-ti.be
```

La dernière étape est simplement d'indiquer le chemin correct du certificat et de la clé à `nginx`, et d'écouter les requêtes adressées au blog sur le port 443. L'ensemble du domaine est maintenant certifié HTTPS.