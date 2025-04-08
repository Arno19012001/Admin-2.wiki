# TP7 : Sécurisation du service mail

Noms des auteurs :  Liam Gerard, Arno Stärkel, Clément Vier
Date de réalisation : 01/04/2025

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  

Tous les services sont sur le vps de Clément.
 
# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  

## 1.1. Configuration au niveau du DNS

Fichier de zone

```
$ORIGIN m1-1.ephec-ti.be.
$TTL 86400

@       IN      SOA     ns.m1-1.ephec-ti.be.    hostmaster.ns.m1-1.ephec-ti>                        2025040301   ; Numéro de série (format YYYYMMDDNN)
                        3600         ; Rafraîchissement (1 heure)
                        1800         ; Requête de mise à jour (30 minutes)
                        1209600      ; Expiration (2 semaines)
                        86400  )     ; Minimum TTL (1 jour)


        IN      NS      ns
        IN      MX 10   mail


ns      IN      A       54.36.181.67
www     IN      A       54.36.181.67
blog    IN      CNAME   www
mail    IN      A       54.36.181.67

shot-n-go       IN      CNAME   www
```

## 1.2. Récupération des fichiers du serveur mail

```
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"
```

Fichier compose.yaml -> modifications: 
* `hostname: mail.m1-1.ephec-ti.be.`
* volumes: `- ~/workflow/reverse_proxy/certbot/conf:/etc/letsencrypt` pour récupérer le certificat letsencrypt de mon domaine (ici il est présent dans mon reverse proxy).

Fichier mailserver.env -> modification:
* `SSL_TYPE=letsencrypt`

## 1.3. Certificats TLS 

Voir ajout du volume dans le point précédent.

## 1.4. Démarrage et test du serveur

Faire un `docker compose up -d` pour lancer le container.

Le serveur mail peut être administré via un simple script `setup.sh`, qui permet notamment d’ajouter des utilisateurs. Ce script peut être appelé depuis l’hôte, comme ceci : `docker exec -it \<containername\> setup \<commande\>`\
La commande helpvous donnera une vision de l’ensemble des commandes disponibles.

Après le lancement du service mail avec `docker compose up -d`, il faut créer un utilisateur dans les 2 mins, créer un second utilisateur et un alias vers le postmaster. Voici comment faire : `docker exec -ti mailserver setup email add clement@m1-1.ephec-ti.be` puis `docker exec -ti mailserver setup alias add postmaster@m1-1.ephec-ti.be clement@m1-1.ephec-ti.be`

Voici le résultat attendu : 
```
$ docker exec -ti mailserver setup email list
* clement@m1-1.ephec-ti.be ( 0 / ~ ) [0%]
    [ aliases -> postmaster@m1-1.ephec-ti.be ]

* liam@m1-1.ephec-ti.be ( 0 / ~ ) [0%]

* arno@m1-1.ephec-ti.be ( 0 / ~ ) [0%]
```

**Attention**, ici j'ai eu une erreur lors de la création du premier user. Voici le message d'erreur : \
```
docker logs mailserver
2025-04-03 17:28:37+00:00 INFO  start-mailserver.sh: Welcome to docker-mailserver v15.0.2
2025-04-03 17:28:37+00:00 INFO  start-mailserver.sh: Checking configuration
2025-04-03 17:28:37+00:00 INFO  start-mailserver.sh: Configuring mail server
2025-04-03 17:28:37+00:00 WARN  start-mailserver.sh: You need at least one mail account to start Dovecot (120s left for account creation before shutdown)
2025-04-03 17:28:47+00:00 WARN  start-mailserver.sh: You need at least one mail account to start Dovecot (110s left for account creation before shutdown)
2025-04-03 17:28:57+00:00 WARN  start-mailserver.sh: You need at least one mail account to start Dovecot (100s left for account creation before shutdown)
2025-04-03 17:29:07+00:00 WARN  start-mailserver.sh: You need at least one mail account to start Dovecot (90s left for account creation before shutdown)
2025-04-03 17:29:20+00:00 ERROR start-mailserver.sh: Cannot find a valid DOMAIN for '/etc/letsencrypt/live/<DOMAIN>/', tried: '', 'mail.m1-1.ephec-ti.be.', 'm1-1.ephec-ti.be.'
2025-04-03 17:29:20+00:00 ERROR start-mailserver.sh: _find_letsencrypt_domain | LETSENCRYPT_DOMAIN appears to be misconfigured, please verify.
2025-04-03 17:29:20+00:00 ERROR start-mailserver.sh: Shutting down
```

Le problème vient du fait que j'essaie d'utiliser le wildcard de mon proxy sauf que je n'ai pas les droits de lecture dessus. \
Solution : 
J'ai changé les permissions de mes dossiers locaux qui contiennent les infos letsencrypt pour que le groupe docker ait les permissions de lecture et d'exécution. Puis j'ai retiré le paramètre SSL_TYPE= pour ajouter les users et le alias. Pour finir, j'ai remis le paramètre SSL_TYPE=letsencrypt et tout à fonctionné correctement.



- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 

```
$ dig mail.m1-1.ephec-ti.be

; <<>> DiG 9.18.30-0ubuntu0.24.04.2-Ubuntu <<>> mail.m1-1.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 59400
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;mail.m1-1.ephec-ti.be.         IN      A

;; ANSWER SECTION:
mail.m1-1.ephec-ti.be.  900     IN      A       54.36.181.67

;; Query time: 120 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Thu Apr 03 16:33:38 CEST 2025
;; MSG SIZE  rcvd: 66
```

La connexion au compte depuis thunderbird fonctionne.

```
2025-04-07T14:39:02.581927+00:00 mail dovecot: auth: passwd-file(clement,130.104.31.74,<PgGEMjEyKNCCaB9K>): unknown user (SHA1 of given password: 1b201a)
2025-04-07T14:39:08.235295+00:00 mail dovecot: auth: passwd-file(clement,130.104.31.74,<PgGEMjEyKNCCaB9K>): unknown user (SHA1 of given password: 1b201a)
2025-04-07T14:39:14.510735+00:00 mail dovecot: auth: passwd-file(clement,130.104.31.74,<PgGEMjEyKNCCaB9K>): unknown user (SHA1 of given password: 1b201a)
2025-04-07T14:39:16.152150+00:00 mail dovecot: imap-login: Disconnected: Connection closed (auth failed, 3 attempts in 14 secs): user=<clement>, method=PLAIN, rip=130.104.31.74, lip=172.22.0.2, TLS, session=<PgGEMjEyKNCCaB9K>
2025-04-07T14:39:20.349711+00:00 mail dovecot: imap-login: Login: user=<clement@m1-1.ephec-ti.be>, method=PLAIN, rip=130.104.31.74, lip=172.22.0.2, mpid=2299, TLS, session=<mtlUMzEyKdCCaB9K>
2025-04-07T14:39:20.536820+00:00 mail dovecot: imap(clement@m1-1.ephec-ti.be)<2299><mtlUMzEyKdCCaB9K>: Disconnected: Logged out in=9 out=488 deleted=0 expunged=0 trashed=0 hdr_count=0 hdr_bytes=0 body_count=0 body_bytes=0
2025-04-07T14:39:21.390770+00:00 mail dovecot: imap-login: Login: user=<clement@m1-1.ephec-ti.be>, method=PLAIN, rip=130.104.31.74, lip=172.22.0.2, mpid=2302, TLS, session=<KvKiMzEyK9CCaB9K>
2025-04-07T14:39:21.556738+00:00 mail dovecot: imap-login: Login: user=<clement@m1-1.ephec-ti.be>, method=PLAIN, rip=130.104.31.74, lip=172.22.0.2, mpid=2303, TLS, session=<nkelMzEyLNCCaB9K>
2025-04-07T14:40:18.806301+00:00 mail dovecot: imap-login: Login: user=<clement@m1-1.ephec-ti.be>, method=PLAIN, rip=130.104.31.74, lip=172.22.0.2, mpid=2408, TLS, session=<4fsONzEyMtCCaB9K>
2025-04-07T14:40:19.188083+00:00 mail dovecot: imap-login: Login: user=<clement@m1-1.ephec-ti.be>, method=PLAIN, rip=130.104.31.74, lip=172.22.0.2, mpid=2410, TLS, session=<g9UUNzEyM9CCaB9K>
2025-04-07T14:40:41.344409+00:00 mail dovecot: imap-login: Disconnected: Connection closed (no auth attempts in 3 secs): user=<>, rip=64.62.156.223, lip=172.22.0.2, TLS handshaking: Connection closed, session=<kURnODEycW1APpzf>
2025-04-07T14:41:01.252475+00:00 mail dovecot: imap-login: Disconnected: Connection closed (no auth attempts in 3 secs): user=<>, rip=64.62.156.231, lip=172.22.0.2, TLS handshaking: Connection closed, session=<Ew2XOTEyf6VAPpzn>
2025-04-07T14:41:12.682973+00:00 mail dovecot: imap-login: Disconnected: Connection closed (no auth attempts in 0 secs): user=<>, rip=64.62.156.227, lip=172.22.0.2, TLS: Connection closed, session=<YX1FOjEy5cVAPpzj>
2025-04-07T14:41:33.205233+00:00 mail dovecot: imap-login: Login: user=<clement@m1-1.ephec-ti.be>, method=PLAIN, rip=130.104.31.74, lip=172.22.0.2, mpid=2550, TLS, session=<kz1+OzEyO9CCaB9K>
```

L'envoie de mail interne fonctionne.

```
X-Mozilla-Status: 0001
X-Mozilla-Status2: 00000000
Return-Path: <clement@m1-1.ephec-ti.be>
Delivered-To: liam@m1-1.ephec-ti.be
Received: from mail.m1-1.ephec-ti.be
	by mail.m1-1.ephec-ti.be with LMTP
	id ZVMkJljS9GcHrwEAmXOBqQ
	(envelope-from <clement@m1-1.ephec-ti.be>)
	for <liam@m1-1.ephec-ti.be>; Tue, 08 Apr 2025 07:38:00 +0000
Received: from localhost (localhost [127.0.0.1])
	by mail.m1-1.ephec-ti.be (Postfix) with ESMTP id 87DDD6DFF6
	for <liam@m1-1.ephec-ti.be>; Tue,  8 Apr 2025 07:38:00 +0000 (UTC)
Message-ID: <e854605c-e8f5-41b2-8765-f9002b62faa8@m1-1.ephec-ti.be>
Date: Tue, 8 Apr 2025 09:37:58 +0200
MIME-Version: 1.0
Content-Language: fr
To: liam@m1-1.ephec-ti.be
From: =?UTF-8?Q?Cl=C3=A9ment_Vier?= <clement@m1-1.ephec-ti.be>
Subject: Test tp7
Content-Type: text/plain; charset=UTF-8; format=flowed
Content-Transfer-Encoding: 8bit

Bonjour Liam,

Test de l'envoie de mail interne de clement Ã  liam.

Bien Ã  toi

ClÃ©ment
```

L'envoi de mail vers l'extérieur fonctionne.
Mail reçu par c.vier@students.ephec.be => [mail](https://github.com/Arno19012001/Admin-2/blob/main/tp_files/Test%20tp7.msg)

La réception de mail depuis l'extérieur fonctionne.
Mail reçu par clement@m1-1.ephec-ti.be => [mail2](https://github.com/Arno19012001/Admin-2/blob/main/tp_files/mail_externe_vers_interne.INBOX_1)

- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 

![image](https://github.com/user-attachments/assets/f5b4cb81-4415-47d1-96ac-b40a3f555f9b)
![image](https://github.com/user-attachments/assets/8297e0d1-68ff-4edb-b1ac-64a50be5414b)
![image](https://github.com/user-attachments/assets/0bcf3630-2b76-47c3-bb6e-f0b89a2b99ab)

![image](https://github.com/user-attachments/assets/413cdbd6-e32b-4f00-a9a2-9aec5fc2c1c9)


### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 
2. Quel est le format de mailbox utilisé?  


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail
- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

### Bonus
Documentez les éventuels bonus mis en place.  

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

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  