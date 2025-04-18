## Identification des biens

![vps_network](https://github.com/user-attachments/assets/83cbacbc-4e5c-458c-8248-46cba79c95cc)

Comme présenté sur le diagramme, nous observons que l'infrastructure comporte deux machines virtuelles (VPS), contenant chacune un ou plusieurs conteneurs Docker. Les conteneurs sont organisés en réseaux gérés par le Docker Engine, et leurs adresses IP sont dynamiques, rendant inutile le fait des préciser dans le schéma.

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

- Id spoofing

  C'est de l'usurpation de l'identité du DNS, on va faire croire au client que nous sommes le DNS et le renvoyer vers des IP's malveillantes.

- Cache poisoning

  Le fait d'envoyer des informations falsifiées dans le résolveur.

- DDOS

  Envoyer un nombre de requêtes important afin de mettre HS le service DNS.

- Tunnelling DNS

  Utiliser le les messages de type DNS afin d'outrepasser les mesures de sécurité mises en places.


WEB : 

- Contrôle d'accès défaillant

  Le manque de contrôle d'accès fait que les utilisateurs peuvent accéder à des fonctions ou données, sensibles.

- Défaillances cryptographiques

  Mauvaise protection des données sensibles --> vol de données ou compromission des comptes

- Injection de SQL

  L'attaquant injecte du code malveillant via une requête SQL

- Conception peu sécurisée

  Le service est mal sécurisé dès sa conception

- Mauvaise configuration de sécurité

  Laisser la configuration par défaut, des inutiles toujours activés, pas de mot de passe

- Des composants vulnérables et non mis à jour

  bibliothèques ou frameworks non mis à jour, comportant des failles connues.

Mail :

 Menaces sur l'intégrité :

  - Interception d'un mail et modification de son contenu
  - ID spoofing
    Se faire passer pour une autre adresse mail source et envoyer des spams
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

| #  | Menace                                  | Probabilité | Impact | Estimation du risque | Contre-mesure |
|----|-----------------------------------------|-------------|--------|-----------------------|----------------|
| 1  | Déni de service                         |   fort          |  fort      |                       |                |
| 2  | Pertes de données                       |   moyen          |  faible      |                       |                |
| 3  | Accès non autorisé par réseau           |  moyen           | fort     |                       |                |
| 4  | Spam et phishing                        |   moyen          |  Faible      |                       |                |
| 5  | Injection de SQL                        |   moyen          | faible       |                       |                |
| 6  | Intrusion physique dans le local serveur|   moyen          |  fort     |                       |                |
| 7  | Intrusion dans le local des backups     |    faible         | TRES FORT       |                       |                |


## Contre-mesures

## Gestion des risques résiduels et procédures de détection/réaction/récupération 

## Amélioration continue