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

> Documentez brièvement les étapes de mise en place du DKIM. 

> Validez cette configuration en montrant un en-tête de mail

```
Received: from mail.m1-9.ephec-ti.be (vps-8fa5d838.vps.ovh.net [54.36.181.34])
	by relay-4.us-west-2.tx-prod (Postfix) with ESMTPS id DF941820FC8
	for <RJBrFPMrD9inUu@dkimvalidator.com>; Thu, 10 Apr 2025 11:16:19 +0000 (UTC)
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=m1-9.ephec-ti.be;
	s=mail; t=1744283777;
	bh=RLOtFauKqxsaAZcUi4dd69+O8qpec0a4DxY28kkJrkY=; h=To:From:Subject;
	b=m6LUh6CG0g0w6x+92F89jepdJuj9XrOBWSX4EB9InTTfbaLT5YoybI19DqVIvfgvj
	 zwXQSPGHYAAcOjwwIbfDV9jIp2wdFxSNBJZi9v0KfEY8x4EpuBNgQ5RP+eeoFMtSJR
	 43Srs1MUq/H6HGNQ5qvt3TAS9vItR4yn6FfmAqVmY1nmSNttNFp1ikPTmgtaOmP6QP
	 BTqm76cLvh+2klO4RSgfg1K7h1PbFT/mkOHaWgied3wTOWBSlkvBjyjdStPBdk3+yQ
	 Gm1JfxDVZmrMhZ37NGL9fs9eWkRkQF/ZN0WTT54d+E10jYjkw8ywkeZVMtOa+e3D90
	 zRFe7cxTO42IQ==
```

> Montrez et commentez le résultat de l'analyse DKIM Validator. 

```
DKIM Signature

Message contains this DKIM Signature:
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=m1-9.ephec-ti.be;
	s=mail; t=1744283777;
	bh=RLOtFauKqxsaAZcUi4dd69+O8qpec0a4DxY28kkJrkY=; h=To:From:Subject;
	b=m6LUh6CG0g0w6x+92F89jepdJuj9XrOBWSX4EB9InTTfbaLT5YoybI19DqVIvfgvj
	 zwXQSPGHYAAcOjwwIbfDV9jIp2wdFxSNBJZi9v0KfEY8x4EpuBNgQ5RP+eeoFMtSJR
	 43Srs1MUq/H6HGNQ5qvt3TAS9vItR4yn6FfmAqVmY1nmSNttNFp1ikPTmgtaOmP6QP
	 BTqm76cLvh+2klO4RSgfg1K7h1PbFT/mkOHaWgied3wTOWBSlkvBjyjdStPBdk3+yQ
	 Gm1JfxDVZmrMhZ37NGL9fs9eWkRkQF/ZN0WTT54d+E10jYjkw8ywkeZVMtOa+e3D90
	 zRFe7cxTO42IQ==


Signature Information:
v= Version:         1
a= Algorithm:       rsa-sha256
c= Method:          relaxed/simple
d= Domain:          m1-9.ephec-ti.be
s= Selector:        mail
q= Protocol:        
bh=                 RLOtFauKqxsaAZcUi4dd69+O8qpec0a4DxY28kkJrkY=
h= Signed Headers:  To:From:Subject
b= Data:            m6LUh6CG0g0w6x+92F89jepdJuj9XrOBWSX4EB9InTTfbaLT5YoybI19DqVIvfgvj
	 zwXQSPGHYAAcOjwwIbfDV9jIp2wdFxSNBJZi9v0KfEY8x4EpuBNgQ5RP+eeoFMtSJR
	 43Srs1MUq/H6HGNQ5qvt3TAS9vItR4yn6FfmAqVmY1nmSNttNFp1ikPTmgtaOmP6QP
	 BTqm76cLvh+2klO4RSgfg1K7h1PbFT/mkOHaWgied3wTOWBSlkvBjyjdStPBdk3+yQ
	 Gm1JfxDVZmrMhZ37NGL9fs9eWkRkQF/ZN0WTT54d+E10jYjkw8ywkeZVMtOa+e3D90
	 zRFe7cxTO42IQ==
Public Key DNS Lookup

Building DNS Query for mail._domainkey.m1-9.ephec-ti.be
Retrieved this publickey from DNS: v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAq3ZZXEzJjbHOheP9yc0b1FnulUSSYicmnbz7+Z/+OrLYp/9dIhhyEui8gWgxlMMglFJbzKSz+cs6O7wdcG53vbmabyu0ZSq6y/x6IRo8Ea+b5xZiMV504XN2TkMxFtSZPgKMWEJl4HwetEQpEpf/EuSxcV9q58CPUDPCq8RrtDRIxGZXVSfedj1i6EJilzJmgw3ujP6jnTqOgKxKo2t9RgxJeEK4Zs8sHUD3OpLeAm0UmYkMxoTDn1T8UiwMnsmKBBPcceIq+lS2iw48dirKhTZCQ+5ll0pmQ1VVL6rJ+mHhD+4HB8vjjRUcyCO+5pnXyrQI9CNxI2c6WCl3gOg/PwIDAQAB
Validating Signature

result = pass
Details: 
```

L'outil DKIMValidator nous demande d'envoyer un email à une adresse qu'il nous fournit. Une fois reçu, il montre que le mail possède effectivement une signature DKIM. Il va ensuite consulter le Resource Record publié par le server DNS correspondant à la clé publique DKIM, afin de prouver que le message a effectivement été émis par le serveur mail du domaine.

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
> Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.

Un second serveur mail a été mis en place. Son nom DNS `mail2.m1-9.ephec-ti.be.` a été intégré à la configuration de `bind` avec une priorité de 20, et une procédure identique à celle du premier serveur a été suivie. Voici maintenant le résultat renvoyé par MXToolBox : 

![20250410_13h19m28s_grim](https://github.com/user-attachments/assets/fc6fdd71-bb63-43c6-9000-5d629f8bdb14)
