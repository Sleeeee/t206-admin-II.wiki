ARENS Benjamin, STAS Justin, VANDERMEULEN Arnaud

## Identification des biens                                

| **Asset**                    | **Catégorie** | **Importance** | **Description**                                                                                                 |
|------------------------------|---------------|----------------|-----------------------------------------------------------------------------------------------------------------|
| VPS                          | Physique      | Élevée         | Trois VPS hébergés chez OVH                                                                                     |
| Mail                         | Logique       | Élevée         | Service mail contenant des comptes et échanges privés (potentiellement confidentiels) des employés de Woodytoys |
| Certificat TLS               | Logique       | Élevée         | Certificat permettant l'authentification de l'entreprise et le chiffrement de ses services                      |
| Backups                      | Logique       | Modérée        | Stockage de données sur site en cas de problème
| DNS                          | Logique       | Modérée        | Service DNS autoritaire sur la zone m1-9.ephec-ti.be.                                                           |
| Base de données des produits | Logique       | Modérée        |                                                                                                                 |
| Réputation                   | Immatérielle  | Modérée        |                                                                                                                 |
| Site web                     | Logique       | Faible         | Site web vitrine permettant de consulter les produits Woodytoys                                                 |

Ci-dessus se trouvent l'ensemble des biens nécessitant d'être sécurisé dans l'infrastructure informatique de Woodytoys. Voici également un schéma permettant de visualiser les relations à la foundation de cette infrastructure : 

![securite](https://github.com/user-attachments/assets/6b757de0-77ad-443c-969a-fae65e4768d6)

Comme présenté sur le diagramme, nous observons que l'infrastructure comporte deux machines virtuelles (VPS), contenant chacune un ou plusieurs conteneurs Docker. Les conteneurs sont organisés en réseaux gérés par le Docker Engine, et leurs adresses IP sont dynamiques, et donc sujettes au changement. Les ports indiqués sont ceux exposés, soit sur le conteneur, soit ceux exposés par l'hôte. Chaque VPS est protégé d'un firewall matériel chez OVH (en plus de notre firewall logiciel `ufw`).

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
| 1  | Déni de service (DoS/DDoS)                                   | Élevée      | Élevé  | Élevé                | Changer le port ssh, mise en place de fail2ban, SpamAssassin et firewall, mise en place de haute disponibilité avec Docker Swarm                                                                         |
| 2  | Intrusion logique par réseau                                 | Élevée      | Élevé  | Élevé                | Changer le port SSH, Instaurer l'accès par clé ssh, fail2ban, firewall,  sécurisation des accès administrateur (enlever la connexion par mot de  passe, ...), hardening du serveur, utilisation de réseaux Docker isolés pour éviter l'exposition inutiles de certains services (PHP, MariaDB), politique de moindre privilège (utilisateurs ayant un minimum de droits), utilisation de protocoles chiffrés (notamment SSH grâce à des clés robustes et HTTPS grâce à un certificat Let's Encrypt renouvelé automatiquement avec certbot par un cron job), mise en place de logging et monitoring, utilisation de secrets ou env files privés pour éviter de récupérer du contenu sensible sur GitHub      |
| 3  | Ingénierie sociale                                           | Modérée     | Élevé  | Élevé                | Prévention et formation du personnel, filtres à phishing (ex: SpamAssassin), politique du moindre privilège (logique comme physique)                                                                     |
| 4  | Perte de données (Défaillance matériel, incident climatique) | Faible      | Élevée | Modéré               | Procédure de contrôle du matériel, envisager de diversifier les hébergeurs, effectuer des backups tous les jours sur une machine locale en transférant via SCP                                 |
| 5  | Vol de données non chiffrées                                 | Modérée     | Modéré | Modéré               | Privilégier les protocoles chiffrés pour tous les échanges, HTTPS, TLS (implicite, explicite) dont le certificat doit être renouvelé automatiquement avec certbot par un cron job, pas de serveur en openRelay, mails chiffrés end-to-end avec PGP, hardening, utilisation de secrets ou env files privés pour éviter de récupérer du contenu sensible sur GitHub                                           |
| 6  | Intrusion physique dans le local du serveur ou des backups   | Faible      | Élevé  | Modéré               | Ne pas ébruiter son emplacement, Mettre en place des procédures et former le personnel autorisé, préventivement                                                                                          |
| 7  | Menaces DNS (ID spoofing, cache poisoning, tunneling)        | Modérée     | Modéré | Modéré               | DNSSEC validant l'authenticité des RR, absence de résolveur public, mise à jour de bind9                                                                                                                 |
| 8  | Défaillances cryptographiques                                | Faible      | Élevé  | Modéré               | Chiffrement de tous les types de trafic (si possible end-to-end), utilisation d'algorithmes à jour (mises à jour logicielles), surveillances des nouveautés en termes de vulnérabilités, hardening, renouvellement du certificat TLS                  |
| 9  | Vulnérabilités logicielles                                   | Modérée     | Modéré | Modéré               | Mises à jour (plusieurs fois par mois) des logiciels et conteneurs Docker, surveillance des nouveautés en termes de vulnérabilités                                                                       |
| 10 | Spam et phishing                                             | Modérée     | Faible | Faible               | SPAMAssassin, DMARC , DKIM , SPF, Firewall, prévention auprès des employés, alignement MX-PTR-A                                                                                                                               |
| 11 | Injection de SQL                                             | Faible      | Modéré | Faible               | Sanitisation des inputs utilisateur (aucun pour le moment), moindre privilège sur la base de donnée (utilisateur doté de peu de droits), isolation de la base de données grâce à un réseau Docker, favoriser des frameworks prenant en charge la sécurité logicielle                                                                            |
| 12 | Conception/configuration peu sécurisée                       | Faible      | Modéré | Faible               | Auditer les changements d'infrastructure et logiciels avant déploiement, employer une politique de moindre privilège, isolation des services ne nécessitant pas de contact extérieur, mise en place de logging et de monitoring, employer des analystes de sécurité (internes ou externes), effectuer des pen tests, hardening |
| 13 | Menaces d'intégrité des mails et blacklisting                | Faible      | Modéré | Faible               | SPAMAssassin, DMARC , DKIM , SPF, chiffrement PGP, alignement MX-PTR-A                                                                                                                                                        |

### Nous priorisons donc les points 1, 2 et 3

### Explications :

1. Vu qu'au sein de notre VPS, notre contenu principal est un site web, que nous hébergeons notre propre serveur DNS et que nous avons de quoi envoyer des mails en utilisant une adresse de l'entreprise. Rendre Hors service l'un de nos services serait dévastateur pour la boîte. Si c'est le VPS, plus aucun service ne fonctionnerait. Si c'est le DNS, plus aucun autre service ne fonctionnerait. Si c'est le WEB, le contenu disponible pour les clients ne leur serait plus accessible et enfin, sans adresse mail, nous ne pouvons pas communiquer de manière professionnelle. 

    La priorité est donc **élevée**.

2. Comme nous sommes partenaire d'un hébergement connu, nous nous attendons à ce que les failles de sécurité de nos VPS soient écumées. Cependant, notre gestion moins minutieuse (en raison de moins d'expérience et de moyens) qu'OVH de l'infrastructure permet sans aucun doute d'agrandir la surface d'attaque. Et si une personne mal intentionnée prenait le contrôle de nos VPS, ce serait catastrophique pour nous. 

    La priorité est donc **élevée**.

3. Étant donné la nature non technique d'une majorité des employés de Woodytoys, nous sommes, comme beaucoup d'entreprises similaires, très susceptibles à l'ingénierie sociale, aussi bien en ligne que physiquement, avec de potentiels dégats majeurs à la clé. Cette pratique est extrêmement courante sur Internet, mais étant donné l'échelle de l'entreprise, la probabilité est jugée modérée.

    La priorité est donc **élevée**.

4. Si nos données sont perdues à cause d'une défaillance matérielle ou naturelles, l'impact serait catastrophique pour nous. Comme l'hébergement se fait en externe, nous plaçons toute notre confiance en notre partenaire ( même si leur site a brûlé il y'a quelques années). 

    La priorité est donc **modérée** vu le grand impact sur notre entreprise.

5. Un vol de données est quelque chose de facile à faire quand les communications ne sont pas chiffrées. Étant donné les nombreuses mesures prises pour chiffrer un maximum du trafic, dans certains cas de bout-en-bout, nous estimons que la probabilité est assez modérée. Par la présence de peu de données réellement sensibles en transit, l'impact serait modéré.

    Nous fixons donc la priorité à **modérée**.

6. Une intrusion physique dans les locaux de notre hébergeur aurait un énorme impact sur nos services. Mais au vu de la renommée de notre partenaire et de la confiance que nous y portons, nous n'attendons qu'une faible probabilité de cette menace. Cela est également valable pour notre infrastructure locale, notamment la salle des backups, qui, étant donné la faible renommée de Woodytoys, est estimée de faible probabilité.

    La priorité est donc **modérée**.

7. Les menaces qui planent sur le protocole DNS sont nombreuses, variées, et assez courantes. DNSSEC permet d'atténuer la vulnérabilité du protocole, ce qui rendrait modérée la probabilité d'un incident dû au DNS. Le risque lié porterait plutôt sur la clientèle et le personnel, dans le cas où ils seraient redirigés vers des répliques malveillantes de nos services, et nos données confidentielles resteraient protégées. C'est pourquoi nous estimons que l'impact serait modéré.
    
    La priorité est donc **modérée**.

8. La cryptographie est au centre de l'Internet aujourd'hui, et la quantité de travail et d'audit effectuée pour assurer des chiffrements robustes est considérable. Comme nous prenons le plus grand soin à employer des algorithmes de chiffrement récents, nous estimons que la probabilité d'une telle faille est relativement faible. Cependant, un tel incident exposerait partiellement nos conversations confidentielles, ce qui aurait potentiellement un impact de grande envergure.

    La priorité est donc **modérée**.

9. Les logiciels que nous employons sont pour la plupart assez réputés, et mis à jour régulièrement par nos soins. Cependant, même dans les grands logiciels, il est encore aujourd'hui monnaie courante de découvrir des failles (ex: [CVE-2025-29927](https://vercel.com/blog/postmortem-on-next-js-middleware-bypass) touchant NextJS). Nous estimons donc que la probabilité est modérée, et son impact pourrait être variable, ce pourquoi nous le fixerons à modéré également.

    La priorité est donc **modérée**.

10. Le spam et le phishing sont des pratiques plutôt courantes, mais nous ne sommes que trois dans l'entreprise, ce qui réduit les risques. Et qui plus est, 3 personnes sensibilisées aux risques liés aux mails. 

    La priorité est donc **faible**.

11. Les injections de SQL sont aussi une pratique basique et fréquente, mais ayant une base de données ne contenant aujourd'hui aucune information sensible, notre exposition à ce type d'attaque est relativement limitée. La porte d'entrée à cette base de donnée (le site web) ne comporte aucune entrée manipulable par l'utilisateur, rendant la probabilité assez faible. Si un tel incident se produisant, il pourrait au pire, mener à une suppression des données contenue dans la DB, ce qui ne serait pas dramatique, mais assez ennuyant à réparer, ce qui nous pousse à évaluer l'impact au statut de modéré.

    La priorité est donc **faible**, mais pourrait potentiellement s'élever selon l'évolution de l'infrastructure.

12. L'erreur étant humaine, des problèmes survenant d'une mauvaise configuration/gestion de l'infrastructure et/ou des logiciels pourrait avoir un certain impact sur le bon fonctionnement de l'entreprise. Nous investissons à cet escient de nombreuses ressources pour minimiser la surface d'attaque, ce qui nous amène à estimer la probabilité comme relativement faible.

    La priorité est donc **faible**.

13. Nos serveurs mails sont aujourd'hui considéré comme robustes, et les clients utilisent le chiffrement PGP, ce qui minimise la probabilité d'une attaque relative à l'intégrité des mails ou un potentiel blacklist du serveur. Cependant, l'enrayement d'un serveur mail aurait un impact notable sur le fonctionnement de l'entreprise, étant au centre de nombreuses communications importantes.

    La priorité est donc **faible**.

## Contre-mesures
- **Hardening** : Mises à jour régulières du vps et des différents services/conteneurs, cleaning des fonctionnalités non utilisées, vérification des ports.
- **SSH** : Changement du port de communication, obligation d'authentification par clé, désactivation du login SSH du superuser. Additionnellement, monitoring des ports 22 (standard SSH) et 23 (Telnet). Documentation interne du port utilisé par SSH.
- **Fail2Ban** : Service atténuant les risques de DoS et d'accès non autorisé par brute force en bannissant les IPs effectuant plusieurs requêtes échouées. Additionnellement, monitorer les adresses bannies.
- **Firewall** : Mise en place d'UFW pour limiter les ports ouverts à ceux strictement nécessaires. Validation notamment grâce à Nmap.
-  **TLS** : Nous créons automatiquement un certificat TLS avec Let's Encrypt pour nos services web et mail. L'utilisation de TLS (implicite et explicite) pour notre service mail est de mise. Nous automatisons une vérification de renouvellement du certificat toutes les 6 heures (comme préconise leur documentation) grâce à un conteneur certbot démarré par un cron job. Documentation de la procédure de renouvellement, de l'emplacement du certificat. 
- **PGP** : Nos clients mail sont tous équipés de paires de clés PGP pour permettre le chiffrement mail de bout-en-bout dans l'ensemble de l'entreprise. Cela atténue donc les risques liés à une intrusion au niveau des données des serveurs mail. Ces clés sont valides un an et renouvelées en même temps pour l'ensemble des clients mail.
- **SpamAssassin** : Logiciel permettant une détection performante des spams grâce à l'analyse des mails entrant selon plusieurs facteurs. Il est activé sur nos serveurs mail, ce qui permet de limiter les spams et tentatives dans l'entreprise.
- **Docker** : Nos services bénéficient d'un niveau d'isolement accru, et une excellente portabilité, grâce à l'emploi exclusif de conteneurs Docker. Les réseaux Docker permettent de limiter l'exposition inutile de services qui ne nécessitent pas de contact avec l'extérieur (ex: PHP, MariaDB).
- **Docker Swarm** : Étant donné notre haute susceptibilité aux Dos/DDoS, il est prévu de mettre en place un système de haute disponibilité de nos services avec Docker Swarm.
- **Politique de moindre privilège** : Notre infrastructure est réfléchie et construite sous le principe de donner le minimum d'accès logiques et physiques permettant à chaque personne de mener à bien ses fonctions. En d'autres termes, tout privilège jugé non indispensable n'est pas accordé, comme par exemple l'accès à la salle de backup par badge nominatif (physique), où bien le mot de passe `root` de la base de données (logique). Cela ne change (pratiquement) rien pour les employés/clients, et cela minimise fortement la propagation d'incidents potentiels. Les différents niveaux d'accès sont documentés et susceptibles à d'éventuells audits/révisions.
- **Logging/Monitoring** : La fonctionnalité de logging de Docker nous permet déjà un certain aperçu des logs. Cependant, c'est relativement léger pour une telle infrastructure. Il est prévu pour le mois prochain d'avoir implémenté un système de centralisation des logs avec la Stack Elastic (ElasticSearch, Logstash, Kibana), et un monitoring de nos service existants avec Grafana. Un logging physique est également mis en place pour les badges magnétiques.
- **Confidentialité** : Au niveau de l'administration système, nous prenons soin de ne pas divulguer de contenus sensibles publiquement, malgré la présence sur GitHub et Docker Hub d'une partie de nos travaux. Nous employons pour cela des variables d'environnements et secrets Docker, documentés en interne.
- **Prévention et formation du personnel** : Pour atténuer le risque le plus probable qu'est l'ingénierie sociale, il est nécessaire d'assurer une éducation correcte du personnel, ainsi que d'établir des procédures permettant d'éviter les cas classiques (ex: "Une demande de virement doit obligatoirement passer par l'accord écrit du trésorier." ). Ces formations et procédures sont évidemment documentées et disponibles pour l'ensemble du personnel.
- **Backups** : Nous mettons en oeuvre une solution de backup sur un site tiers. Les backups sont effectués toutes les 12 heures grace à un cron job lançant un shell script permettant de récupérer par SCP les fichiers importants sur le serveur de backup. Cette durée nous autorise un juste milieu entre la perte d'une quantité raisonnable d'informations métier et un temps de procédure de backup ne demandant pas trop d'efforts. Étant donné l'actuelle faible quantité d'informations à copier sur l'ensemble de l'infrastructure de Woodytoys, nous pouvons nous permettre d'effectuer des backups très réguliers : la procédure visée est très simple (shell script et SCP), et peu demandante (cron job automatique, durée de 1 à 5 minutes maximum). Nous documentons les personnes responsables de ces backups, celles qui y ont accès, le lieu du stockage. Une procédure précise de backup est mise en place. Additionnellement, une procédure de monitoring permet de notifier le personnel responsable d'un échec du backup.
- **DNSSEC** : Notre service bind9 est équipé de sécurisation DNSSEC, ce qui permet aux clients DNS d'être certifiés de la validité de nos Resource Records. La zone parente a également enregistré un DS, permettant avec certitude de déléguer son autorité à notre serveur autoritaire.
- **DKIM** : Tous nos mails sont équippés d'une signature DKIM permettant d'authentifier le serveur envoyant le mail. Cette signature permet donc aux destinataires de valider l'identité de leurs correspondant, et donc éviter de potentiels spams/phishing.
- **DMARC** : La politique DMARC nous permet d'adopter un comportement strict envers les potentiels spams (par exemple les mettre en quarantaine). Cela nous permet également d'atténuer l'impact de spams/phishing.
- **SPF** : Un Resource Record de type TXT placé dans la zone DNS indique au public quels serveurs mails sont autorisés à envoyer des mails. Cela permet encore une fois d'atténuer l'impact de spams/phishing.
- **Alignement MX-PTR-A** : Pour assurer que nos servers ne soient pas flaggés comme origines de spam, nous nous sommes assurés de la cohérence des records MX PTR et A pour chaque serveur.
- **Choix judicieux des frameworks** : Dans le cadre de projets logiciels, nous faisons attention de sélectionner des frameworks adaptés, populaires et sécurisés. Nous limiterons dans la mesure du possible la quantité de librairies additionnelles sans grande valeur ajoutée, pour limiter les risques de vulnérabilité.
- **Audits des changements** : Chaque modification d'infrastructure ou de code sera dans un premier temps sujette à des vérifications/validations par un gestionnaire d'infrastructure. Cela permet de minimiser l'erreur humaine, et d'ainsi réduire grandement notre incidence sur la surface d'attaque.
- **Surveillance des nouveautés en termes de failles de sécurité** : Les employés responsables de l'infrastructure mènent une veille sur les technologies utilisées et leurs nouvelles vulnérabilités grâce à des outils tels que Vulners, le Dependabot de GitHub, ou encore CVE Trends. Pour aller plus loin, envisager de se renseigner sur les nouveautés plus globales en termes de sécurité.
- **Sanitisation des input** : Nous ne sommes pas actuellement concernés par des entrées utilisateur, mais il est important de prendre connaissance de cette mesure en cas d'évolution de l'infrastructure. Nous privilégierons à cet escient des frameworks disposant de sanitisation built-in.
- **Emploiement d'analystes et pen tests** : Nous prévoyons d'embaucher plusieurs experts en sécurité pour effectuer des analyses poussées et régulières sur l'ensemble de l'infrastructure. Additionnellement, nous engagerons une entreprise tierce pour effectuer des tests de pénétration une fois par an.
- **Diversification des hébergeurs** : Afin de limiter les dégâts qui pourraient être causés par un incident du côté d'OVH, nous prévoyons également de diversifier les hébergeurs de nos VPS, et donc augmenter la résilience de notre infrastructure.

## Risques résiduels : 

Nous prévoyons déjà des mesures contre une majorité des risques, mais deux risques contre lesquels nous sommes toujours vulnérables retiennent notre attention : 
- **DoS/DDoS** : Une attaque de déni de service sur notre site reste toujours un des risques majeurs, et même si nous avons mis de multiples contre-mesures en place, il est toujours relativement simple de faire tomber nos serveurs avec un peu de recherche. Dans le cas où un incident de ce type se produirait, nous bloquerons l'ensemble de l'infrastructure à l'extérieur, et enverrons des mails d'information à nos clients en nous excusant du désagrément.

- **Incidents climatiques** : Il est assez compliqué pour nous de prendre des mesures concrètes contre ce genre d'incidents, ce qui nous rend toujours vulnérables. Comme indiqué précédemment, nous envisageons fortement la possibilité de diversifier les hébergeurs de nos services afin d'augmenter notre résilience face à ce genre de problèmes. Dans le cas où un incident de ce type nous ferait perdre nos données, nos backups permettraient de récupérer aisément une quantité raisonnable de données dans les plus brefs délais.

## Procédures de détection/réaction/récupération 

- **RPO (Recovery Point Objective)** : 

  Nous décidons d'accepter une perte de maximum 12h de données. 24 Heures serait acceptable mais nous ne pouvons pas nous permettre de manquer de fiabilité auprès de notre clientèle. Comme expliqué dans la procédure de backup, 12h est un juste milieu permettant au business de continuer ses activités en limitant le contrecoup du rollback, sans pour autant être trop intrusif pour l'entreprise (12h permet d'effectuer les procédures lorsque les employés ne sont pas au travail). La petite échelle de l'entreprise nous permet facilement d'être assez exigent avec cette métrique, ce qui optimise la résilience globale du système.

- **RTO (Recovery Time Objective)** : 

  En terme de temps de récupération acceptable, 4 heures est le maximum en comptant la réaction, la détection et l'analyse. Une durée supérieure à 4h serait trop dévastatrice, et pour notre image par rapport aux clients (site web), et pour la continuité de nos opérations (mail et DNS), ce qui nous pousse à limiter cette valeur. Encore une fois, étant donné la petite échelle de notre entreprise, et les mesures de sécurité déployées, notamment en termes de logging et monitoring, un incident serait rapidement détecté. La présence d'un administrateur 24/7, que ce soit sur site, ou bien de garde chez lui, nous permet de prendre les mesures nécessaires rapidement, même pendant la nuit et les weekends.

### Amélioration continue: 

Les mesures de sécurité déployées sont actuellement jugées suffisantes pour protéger l'infrastructure Woodytoys, mais étant donné l'expansion de l'entreprise et les dangers de plus en plus nombreux sur Internet, nous nous devons de mener une veille technologique afin de renforcer continuellement l'infrastructure de l'entreprise. Nos procédures de logging et monitoring nous permettent déjà à ce jour de détecter des points d'amélioration et de valider le bon fonctionnement du système informatique. Comme indiqué précédemment, nous emploierons des spécialistes externes afin de tester nos mesures de sécurité pour nous permettre de les améliorer. Ce document sera également sujet à d'ultérieures re-publications selon les nouveaux services introduits par l'entreprise dans le futur.

Pour un futur proche, les actions concrètes nous permettant de renforcer l'infrastructure seraient la diversification d'hébergeurs et la formation des employés.


