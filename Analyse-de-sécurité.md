ARENS Benjamin, STAS Justin, VANDERMEULEN Arnaud

## Identification des biens                                

| **Asset**                    | **Catégorie** | **Importance** | **Description**                                                                                                 |
|------------------------------|---------------|----------------|-----------------------------------------------------------------------------------------------------------------|
| VPS                          | Physique      | Élevée         | Trois VPS hébergés chez OVH                                                                                     |
| Mail                         | Logique       | Élevée         | Service mail contenant des comptes et échanges privés (potentiellement confidentiels) des employés de Woodytoys |
| Certificat TLS               | Logique       | Élevée         | Certificat permettant l'authentification de l'entreprise et le chiffrement de ses services                      |
| DNS                          | Logique       | Modérée        | Service DNS autoritaire sur la zone m1-9.ephec-ti.be.                                                           |
| Base de données des produits | Logique       | Modérée        |                                                                                                                 |
| Réputation                   | Immatérielle  | Modérée        |                                                                                                                 |
| Site web                     | Logique       | Faible         | Site web vitrine permettant de consulter les produits Woodytoys                                                 |

Ci-dessus se trouvent l'ensemble des biens nécessitant d'être sécurisé dans l'infrastructure informatique de Woodytoys. Voici également un schéma permettant de visualiser les relations à la foundation de cette infrastructure : 

![securite](https://github.com/user-attachments/assets/2ef230f8-d53e-407f-aba1-290149c3c14b)

Comme présenté sur le diagramme, nous observons que l'infrastructure comporte deux machines virtuelles (VPS), contenant chacune un ou plusieurs conteneurs Docker. Les conteneurs sont organisés en réseaux gérés par le Docker Engine, et leurs adresses IP sont dynamiques, rendant inutile le fait de les préciser dans le schéma. Les ports indiqués sont ceux exposés, soit sur le conteneur, soit ceux exposés par l'hôte.

Notre service DNS permet aux clients/employés/autres de contacter nos serveurs par le biais de leurs noms de domaine. De ce fait, il est nécessaire qu'il soit accessible de l'extérieur, sur les ports standards 53 TCP et UDP.

Le service web permet de consulter les produits Woodytoys. Plusieurs conteneurs sont liés à ce service, avec comme porte d'entrée, nginx. Il permet de servir les fichiers web aux utilisateurs, internes comme externes. Pour cela, l'hôte doit exposer ses ports 80 (HTTP) et 443 (HTTPS). Notons ici que les connexions HTTP sont automatiquement redirigérs vers le port HTTPS. Le conteneur PHP permet de récupérer côté serveur les produits contenus dans la base de données. Il est donc inutile de lier ces conteneurs à l'extérieur : le conteneur MariaDB ne peut communiquer qu'avec le conteneur PHP, tandis que ce dernier possède également un réseau dédié pour échanger avec nginx.

Nous disposons également d'un service mail, géré par Docker Mailserver (Postfix + Dovecot), disponible pour les employés Woodytoys. Pour que ces derniers puissent échanger des mails depuis leurs machines, il est indispensable d'exposer les ports à l'extérieur : SMTP, ESMTP et IMAP, avec chiffrement TLS implicite et explicite.

## Vulnérabilités et menaces

Ici nous allons séparer la partie machine hôte (vps) et les services hébergés dessus, puisque qu'une fois la machine hôte compromise d'une manière ou d'une autre, les services suivent.

### Le VPS

Les risques physiques : 

- Inondation
- Incendie
- Tremblement de terre
- Destruction stratégique en cas de guerre
- Intrusion par accès matériel

Les risques software :

- Toute attaque afin de s'introduire dans le vps (brut force et autres)
- DDOS (Distributed denial of service)

### Les services

DNS :

- Id spoofing : C'est de l'usurpation de l'identité du DNS, on va faire croire au client que nous sommes le DNS et le renvoyer vers des IP's malveillantes.

- Cache poisoning : Le fait d'envoyer des informations falsifiées dans le résolveur.

- DDOS : Envoyer un nombre de requêtes important afin de mettre HS le service DNS.

- Tunnelling DNS : Utiliser les messages de type DNS afin d'outrepasser les mesures de sécurité mises en places.

WEB : 

- Contrôle d'accès défaillant : Le manque de contrôle d'accès fait que les utilisateurs peuvent accéder à des fonctions ou données, sensibles.

- Défaillances cryptographiques : Mauvaise protection des données sensibles --> vol de données ou compromission des comptes

- Injection de SQL : L'attaquant injecte du code malveillant via une requête SQL

- Conception peu sécurisée : Le service est mal sécurisé dès sa conception

- Mauvaise configuration de sécurité : Laisser la configuration par défaut, des inutiles toujours activés, pas de mot de passe

- Des composants vulnérables et non mis à jour : Bibliothèques ou frameworks non mis à jour, comportant des failles connues.

Mail :

 Menaces sur l'intégrité :

  - Interception d'un mail et modification de son contenu
  - ID spoofing
    Se faire passer pour une autre adresse mail source et envoyer des spams ou des mails de phishing
  - Mauvaise configuration des serveurs
  
 Menaces sur la disponibilité :

  - DDOS
  - Une mauvaise configuration peut résultat d'un blacklisting auprès des autres serveurs mail

 Courriers indésirables :

  - Spam : Courriels indésirables souvent publicitaires ou malveillants
  - Phishing (Hameçonnage) : Mails frauduleux visant à voler des informations sensibles
  - Diffusion de logiciels malveillants : Envoi de pièces jointes ou liens infectés (virus, ransomware…)
  - Ingénierie sociale : Manipulation psychologique pour soutirer des données ou inciter à une action


## Analyse des risques

| #  | Menace                                                       | Probabilité | Impact | Estimation du risque | Contre-mesures                                                                                                                                                                                           |
|----|--------------------------------------------------------------|-------------|--------|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1  | Déni de service (DoS/DDoS)                                   | Élevée      | Élevé  | Élevé                | Changer le port ssh, mise en place de fail2ban, SpamAssassin et Firewall, mise en place de haute disponibilité avec Docker Swarm                                                                         |
| 2  | Intrusion logique par réseau                                 | Élevée      | Élevé  | Élevé                | Changer le port SSH, Instaurer l'accès par clé ssh, fail2ban, Firewall,  Sécurisation des accès administrateur (enlever la connexion par mot de  passe, ...), utilisation de Docker pour l'isolement     |
| 3  | Ingénierie sociale                                           | Modérée     | Élevé  | Élevé                | Prévention et formation du personnel, filtres à phishing (ex: SpamAssassin), politique du moindre privilège (logique comme physique)                                                                     |
| 4  | Perte de données (Défaillance matériel, incident climatique) | Faible      | Élevée | Modéré               | Procédure de contrôle du matériel, envisager de différencier les hébergeurs, effectuer des backups plusieurs fois par mois sur une machine locale en transférant via SCP                                 |
| 5  | Vol de données non chiffrées                                 | Modérée     | Modéré | Modéré               | Privilégier les protocoles chiffrés pour tous les échanges, HTTPS, TLS (implicite, explicite), pas de serveur en openRelay, mails chiffrés end-to-end avec PGP                                           |
| 6  | Intrusion physique dans le local du serveur ou des backups   | Faible      | Élevé  | Modéré               | Ne pas ébruiter son emplacement, Mettre en place des procédures et former le personnel autorisé, préventivement                                                                                          |
| 7  | Menaces DNS (ID spoofing, cache poisoning, tunneling)        | Modérée     | Modéré | Modéré               | DNSSEC validant l'authenticité des RR, absence de résolveur public, mise à jour de bind9                                                                                                                 |
| 8  | Défaillances cryptographiques                                | Faible      | Élevé  | Modéré               | Chiffrement de tous les types de trafic (si possible end-to-end), utilisation d'algorithmes à jour (mises à jour logicielles), surveillances des nouveautés en termes de vulnérabilités                  |
| 9  | Vulnérabilités logicielles                                   | Modérée     | Modéré | Modéré               | Mises à jour (plusieurs fois par mois) des logiciels et conteneurs Docker, surveillance des nouveautés en termes de vulnérabilités                                                                       |
| 10 | Spam et phishing                                             | Modérée     | Faible | Faible               | SPAMAssassin, DMARC , DKIM , SPF, Firewall, prévention auprès des employés                                                                                                                               |
| 11 | Injection de SQL                                             | Faible      | Modéré | Faible               | Sanitisation des inputs utilisateur (aucun pour le moment), favoriser des frameworks prenant en charge la sécurité logicielle                                                                            |
| 12 | Conception/configuration peu sécurisée                       | Faible      | Modéré | Faible               | Auditer les changements d'infrastructure et logiciels avant déploiement, employer une politique de moindre privilège, employer des analystes de sécurité (internes ou externes), effectuer des pen tests |
| 13 | Menaces d'intégrité des mails et blacklisting                | Faible      | Modéré | Faible               | SPAMAssassin, DMARC , DKIM , SPF, chiffrement PGP                                                                                                                                                        |

| #  | Menace                                  | Probabilité | Impact | Estimation du risque | Contre-mesure |
|----|-----------------------------------------|-------------|--------|-----------------------|----------------|
| 1  | Déni de service                         |   fort          |  fort     |     élevée                 | changer le port ssh, mise en place de fail2ban, SpamAssassin et Firewall              |
| 2  | Pertes de données ( Défaillance matériel, incident climatique) | faible  |  fort     |    moyenne  | Procédure de contrôle du matériel, Garder un oeil sur l'hébergement OVH, Prévoir des unités de Back up sur un autre site physique  |
| 3  | Accès non autorisé par réseau           |  fort           | fort     |     élevée                 | Changer le port SSH, Instaurer l'accès par clé ssh, fail2ban, Parefeu, Sécurisation des accès administrateur (enlever la connexion par mot de passe, ...)  |
| 4  | Spam et phishing                        |   moyen          |  faible  |   faible                   | SPAMAssassin, DMARC , DKIM , SPF, firewall              |
| 5  | Injection de SQL                        |   moyen          | faible   |    faible                  | Sécurisation des champs d’input |
| 6  | Intrusion physique dans le local serveur|   faible          |  fort    |   faible                  | Mettre en place des procédures et former le personnel préventivement, dans notre cas, s'informer sur la fiabilité de notre hébergeur |
| 7  | Intrusion dans le local des backups     |    faible        | fort     |   moyenne                  | Ne pas ébruiter son emplacement, Mettre en place des procédures et former le personnel autorisé, préventivement |
| 8  | Vol de données car données en clair     |    moyen         | fort     |   élevé                         | HTTPS, TLS (implicite, explicite), pas de serveur en openRelay, séparer la DB de la machine hôte du site web |

### Nous priorisons donc les points 1 ,3 et 8

### Explications :

1. Vu qu'au sein de notre VPS, notre contenu principal est un site web, que nous hébergeons notre propre serveur DNS et que nous avons de quoi envoyer des mails en utilisant une adresse de l'entreprise. Rendre Hors service l'un de nos services serait dévastateur pour la boîte. Si c'est le VPS, plus aucun service ne fonctionnerait. Si c'est le DNS, plus aucun autre service ne fonctionnerait. Si c'est le WEB, le contenu disponible pour les clients ne leur serait plus accessible et enfin, sans adresse mail, nous ne pouvons pas communiquer de manière professionnelle. 

    La priorité est donc **élevée**.

2. Si nos données sont perdues à cause d'une défaillance matérielle ou naturelles, l'impact serait catastrophique pour nous. Comme l'hébergement se fait en externe, nous plaçons toute notre confiance en notre partenaire ( même si leur site a brûlé il y'a quelques années). 

    La priorité est donc **moyenne** vu le grand impact sur notre entreprise.

3. Comme nous sommes partenaire d'un hébergement connu, nous nous attendons à ce que les failles de sécurité de nos VPS soient écumées. Et si une personne mal intentionnée prenait le contrôle de nos VPS, ce serait catastrophique pour nous. 

    La priorité est donc **élevée**.

4. Le spam et le phishing sont es pratiques plutôt courantes, mais nous ne sommes que trois dans l'entreprise, ce qui réduit les risques. Et qui plus est, 3 personnes sensibilisées aux risques liés aux mails. 

    La priorité est donc **faible**.

5. Les injections de SQL sont aussi monnaies courantes mais n'ayant aucune données sensible et une base de données limitée, la priorité est **faible ** 

6. Une intrusion physique dans les locaux de notre hébergeur aurait un énorme impact sur nos services. Mais au vu de la renommée de notre partenaire et de la confiance que nous y portons, nous n'attendons qu'une faible probabilité de cette menace. 

    La priorité est donc **moyenne**.

7. Une intrusion physique dans les locaux contenants les backup, serait dévastatrice. Mais, notre entreprise n'ayant aucune renommée, nous considérons pour l'instant que la probabilité est faible.

    La Priorité est donc **faible**.

8. Un vol de données est quelque chose de facile à faire quand les communications ne sont pas chiffrées. Notre estimation de la probabilité est moyenne, et ce serait une catastrophe pour nous.

    Nous fixons donc la priorité en **élevé**.



## Contre-mesures

- Mettre à jour constamment le vps et les différents services (n'est pas dans le tableau car général)
- Mise en place des sécurités SSH(clé et port) - DDOS et Accès non autorisé
   
   Nous allons donc changer le port par défaut de SSH du VPS. Ensuite nous mettons en place le fait de pouvoir se connecter grâce à une clé SSH. Et nous enlevons la possibilité de se connecter par mot de passe.
   
   Nous documenterons donc quel port par défaut aura été choisi et qui aura les accès ssh pour se connecter sur la machine directement.
   Nous mettons en place un monitoring pour checker si quelqu'un de non autorisé essaye de se connecter vie le port par défaut de ssh et le nouveau que nous avons mis en place.
-  Mettre en place fail2ban nous permettrait d'automatiser le bannissement des ip source de tentative de connexion suspicieuse et de toute tentative de DDOS.

    Mettre en place les logs des adresses ip ban par fail2ban et faire des backups de ces logs. 
-  Mettre en place tout le côté cryptographie

    Nous créons automatiquement un certificat https avec letsencrypt pour notre service web et mail. L'utilisation de TLS (implicite et explicite) pour notre service mail est de mise.

   Nous faisons un checking automatique toutes les 6 heures du certificat letsencrypt (comme préconise leur documentation).
   Documentation d'où se trouve le certificat letsencrypt.
- La mise en place de Backup

   Nous mettons en oeuvre une solution de backup sur un site tiers.

   Nous documentons les personnes responsables de ces backups, celles qui y ont accès, le lieu du stockage.
   Une procédure précise de backup est mise en place.

- Accès régulé du site de stockage de backup

  Mise en place de logs d'accès au local grâce à des cartes magnétiques nominatives.

## Gestion des risques résiduels et procédures de détection/réaction/récupération 

- RPO (Recovery Point Objective) : 

  Nous décidons d'accepter une perte de maximum 12h de données. 24 Heures serait acceptable mais nous ne pouvons pas nous permettre de manquer de fiabilité auprès de notre clientèle.

- RTO (Recovery Time Objective) : 

  En terme de temps de récupération acceptable, 4 heures est le maximum en comptant la réaction, la détection et l'analyse. Nous nous devons de garder une image de marque auprès de nos clients.

## Amélioration continue

Notre cybersecurity engineer sera chargé de s'informer continuellement sur les nouvelles failles connues, les nouvelles technologies sur le marché et de veiller à maintenir les défenses efficaces et à jour. Une demande régulière auprès d'hackeur éthiques afin de trouver de nouvelles failles, sera faite.  