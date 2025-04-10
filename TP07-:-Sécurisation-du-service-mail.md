# TP7 : Sécurisation du service mail

Noms des auteurs :  ARENS Benjamin, STAS Justin, VANDERMEULEN Arnaud
Date de réalisation : 03/04/2025

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  
 
# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  
- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 
- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 

### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 
2. Quel est le format de mailbox utilisé?  


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

> Indiquez et analyser les ports ouverts pour le chiffrement du mail

Les différents ports concernent chacun un protocole mail. Nous ferons ici la différence entre les protocoles en TLS excplicite, qui initient une conversation en clair, et puis démarrent le chiffrement par l'utilisation du flag STARTTLS, et les protocoles en TLS implicite, qui chiffrent la communication dès le début, ce qui veut dire qu'aucun STARTTLS n'est envoyé. Voici les différents ports associés au service mail : 

- 25 : SMTP explicite
- 143 : IMAP explicite
- 465 : ESMTP implicite
- 587 : ESMTP explicite
- 993 : IMAP implicite

> Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
> Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?

Sur la capture Wireshark ci-dessous, nous observons que la communication débute directement en TLS (le Client Hello se trouve directement après la poignée de main TCP). Aucun paquet n'est transmis directement en SMTP clair, et l'échange est effectué avec le port 465 du serveur, il s'agit donc de TLS implicite.

![wireshark_mail](https://github.com/user-attachments/assets/6279007e-3188-420c-8ebd-32b90c5f113a)

> Même question pour la réception.

L'échange IMAP est similaire : aucun paquet IMAP n'est transmis en clair, et donc aucun STARTTLS n'est envoyé. Le serveur utilise le port 993 pour la conversation, indiquant un TLS implicite.

![20250410_06h39m34s_grim](https://github.com/user-attachments/assets/166f5dc7-a4bc-46fb-b079-1f3558bd9f20)

### Bonus - TLS implicite

Nous avons réfléchi à la possibilité de n'utiliser que du TLS implicite, pouvant instinctivement apporter une sécurité renforcée par le chiffrement intégral de la conversation. Cependant, nos recherches nous indique que c'est une idée assez maladroite. En effet, forcer le TLS implicite nécessiterait de fermer les [ports standards](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) proposés par l'IANA, et donc de ne pas suivre les conventions. Cela aurait comme conséquences de rejeter tous les clients mail essayant d'atteindre les ports TLS explicites, et donc de causer plus de problèmes qu'en résoudre. Nous avons donc écarté la possibilité d'utiliser exclusivement du TLS implicite, pour rester dans les meilleures pratiques d'Internet.

### Bonus - PGP

Pour améliorer davantage la sécurité de nos échanges mail, nous avons mis en place du chiffrement bout-en-bout grâce à PGP. Pour celà, nous avons utilisé un plugin Thunderbird, nous permettant de créer des paires de clés. Pour chiffrer un message, un utilisateur devra employer la clé publique de son destinataire. Ce dernier n'aura qu'à utiliser sa clé privée pour déchiffrer le message. Une fois ce mécanisme mis en place, nous pouvons observer que les mails envoyés sont à présent chiffrés dans le stockage du serveur mail : 

```
-----BEGIN PGP MESSAGE-----

wcDMA/UcaMX7CilJAQwAxm4oMkuWGWQgAw17WTGg9wuqLhIZvUPPdJmXUDF7ui8/CHxxXzZRtzdp
u8bGLRLufJ/2C2uwTcjyxM3xvkDIbZqehN5+GPD3+wAIiIh1zhIOXkcmooXegKHZ74L23mv2vB78
IQ+CDL1iMOS+g6tB4xexIt1h/sEm/L5kXPm5aKRaLOOQ91oSVHXJCmOx8EUiZiRlhrYoSbNCinnA
srlwY8PnAHgCBxDJlvETN4Y4tK+Tk6OwK2m6egrsaR2CjiFqk5dSZk2Ek3c4U7N3bhg0zj/JzZLC
vZcwLlvqJ3TCJoc7k/QP0hCvFLHSbVspnm+VjT9LaoVog3VnP5Q7a/T49zBq6jfySwhyQaFwL7cS
...
-----END PGP MESSAGE-----
```

Le corps du mail est maintenant chiffré, et ne peut être déchiffré que par le MUA du destinataire, possédant la clé privée.

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.  
### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

Pour tester l'envoi d'un email suspect, nous rédigeons depuis une adresse mail externe, un email contenant la chaine de caractères `XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X` dans le corps de l'email, comme conseillé par [SpamAssassin](https://spamassassin.apache.org/gtube/). En consultant la boite mail du destinataire, nous observons directement que le mail se trouve dans le dossier de spam : 

![20250410_08h50m47s_grim](https://github.com/user-attachments/assets/052a1b64-bf97-4650-8f3e-73e886e6691f)

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  