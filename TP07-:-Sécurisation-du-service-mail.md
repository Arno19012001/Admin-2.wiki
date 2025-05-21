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

* Pour le protocole `smtp` : 587, 465, 25 
* Pour le protocole `imap` : 993, 143 

Les ports du protocole `pop3` ne sont pas mappé via docker.

- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

J'ai essayé de faire une capture Wireshark mais cela n'a rien capturé.

Pour l'envoi c'est le protocole `smtp` qui est utilisé. Généralement sur le port 587. Il s'agit de TLS explicite via STARTTLS.

Pour la réception c'est le protocole `imap` qui est utilisé. Généralement sur le port 993. Il s'agit de TLS implicite.

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.  



### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  

Le Record spf a été correctement configuré. On autorise notre Record MX et refuse tout les autres.

![image](https://github.com/user-attachments/assets/a67eaaba-7a43-4af5-b44d-3f79f2dd3608)

- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

L'envoi vers une adresse gmail ne fonctionne toujours pas.

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 

Pour générer la paire de clés : `docker exec -it \<CONTAINER NAME\> setup config dkim`

```
$ docker exec -it mailserver setup config dkim
2025-04-10 07:21:56+00:00 INFO  open-dkim: Creating DKIM private key '/tmp/docker-mailserver/opendkim/keys/m1-1.ephec-ti.be/mail.private'
```

Ensuite, il faut aller voir dans ce fichier pour trouver le RR à placer dans notre dns pour mettre la clé publique à disposition.
`~/workflow/admin/mail/docker-data/dms/config/opendkim/keys/m1-1.ephec-ti.be$ nano mail.txt`

Voila le RR,
```
mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAme2ToG3Bd8/bsM4jBs+05/JvyWNMEfoezcz0n2AU4/SeGOwRN+U5rENiH1ifjxuNlsIkvuF/sQCQTID122nSkxQ1U+PUVbcirlT0oWjvLE+tzkusrWqH2zvkVft8T8Au7+0cTqy9YNEBJdguInpxf9su1a6MyY+gSVobDiLkoEcRjfkNgpA7jlymoCkxbLHDb6FjIksuFwQP/l"
          "9uRxU82h3ICBqGXg2m4Fr/A0iv9lOfF42cIj/JNDnhCOHRXhsBxwG7xBD9K6HSWDKr0YS7SrrrQnvRNG4FvDXcimLhcFQhXao8WNhYOUB11XQqmMD21TA9oQwXgedw/MOYbvCkWwIDAQAB" )  ; ----- DKIM key mail for m1-1.ephec-ti.be
``` 

- Validez cette configuration en montrant un en-tête de mail

```
Received: from mail.m1-1.ephec-ti.be (mail.m1-1.ephec-ti.be [54.36.181.67])
	by relay-3.us-west-2.tx-prod (Postfix) with ESMTPS id 8ADED17D26B
	for <i3s1mz6mlgt0v2@dkimvalidator.com>; Thu, 10 Apr 2025 08:09:44 +0000 (UTC)
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=m1-1.ephec-ti.be;
	s=mail; t=1744272582;
	bh=HdsPtZ9jOvB1h15yXybuRbLESOO73ekrs1TKMrpl8dA=; h=To:From:Subject;
	b=GWL3jev8vYgru2i+B8mnpOraoY6OvEHla+UWbc6cazPtM2Q0agnQfFzNtmjRUo056
	 RDd62Vbw6+ifO5h74l0LcOqdQvUJ/CxsOvcLWg9m2yVguRXjmM6jLl6gLbu6glZPaH
	 0X1XA+IsrmMQa/eZpFTjyA4+NXcG3qUWlDW2pxYZ3h7os/Giz7gX0PREouTALswgly
	 xTdT/kH1JOdlUOHggvtEBp1hE0HsN5p0xU48GeYagM2tcCqalacVownrNC2FqCIKZR
	 ikm0Crz/lRhg8RCZIK2xcyqljI4CDO1GJtfntwmP0MrlWvWA7v8YpAaCPP5Ey7izuO
	 BEyhldI5vyeMg==
Message-ID: <a9574543-bb9c-477d-b7c9-9633e62e614f@m1-1.ephec-ti.be>
Date: Thu, 10 Apr 2025 10:09:43 +0200
MIME-Version: 1.0
Content-Language: fr
To: i3s1mz6mlgt0v2@dkimvalidator.com
From: =?UTF-8?Q?Cl=C3=A9ment_Vier?= <clement@m1-1.ephec-ti.be>
Subject: Test DKIM
Content-Type: text/plain; charset=UTF-8; format=flowed
Content-Transfer-Encoding: 7bit
```

- Montrez et commentez le résultat de l'analyse DKIM Validator. 

La validation de MXToolbox
![image](https://github.com/user-attachments/assets/3a25c78c-0d18-477a-bd75-6f175222c1c3)

La validation de DKIM Validator
```
DKIM Information:
DKIM Signature

Message contains this DKIM Signature:
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=m1-1.ephec-ti.be;
	s=mail; t=1744272582;
	bh=HdsPtZ9jOvB1h15yXybuRbLESOO73ekrs1TKMrpl8dA=; h=To:From:Subject;
	b=GWL3jev8vYgru2i+B8mnpOraoY6OvEHla+UWbc6cazPtM2Q0agnQfFzNtmjRUo056
	 RDd62Vbw6+ifO5h74l0LcOqdQvUJ/CxsOvcLWg9m2yVguRXjmM6jLl6gLbu6glZPaH
	 0X1XA+IsrmMQa/eZpFTjyA4+NXcG3qUWlDW2pxYZ3h7os/Giz7gX0PREouTALswgly
	 xTdT/kH1JOdlUOHggvtEBp1hE0HsN5p0xU48GeYagM2tcCqalacVownrNC2FqCIKZR
	 ikm0Crz/lRhg8RCZIK2xcyqljI4CDO1GJtfntwmP0MrlWvWA7v8YpAaCPP5Ey7izuO
	 BEyhldI5vyeMg==


Signature Information:
v= Version:         1
a= Algorithm:       rsa-sha256
c= Method:          relaxed/simple
d= Domain:          m1-1.ephec-ti.be
s= Selector:        mail
q= Protocol:        
bh=                 HdsPtZ9jOvB1h15yXybuRbLESOO73ekrs1TKMrpl8dA=
h= Signed Headers:  To:From:Subject
b= Data:            GWL3jev8vYgru2i+B8mnpOraoY6OvEHla+UWbc6cazPtM2Q0agnQfFzNtmjRUo056
	 RDd62Vbw6+ifO5h74l0LcOqdQvUJ/CxsOvcLWg9m2yVguRXjmM6jLl6gLbu6glZPaH
	 0X1XA+IsrmMQa/eZpFTjyA4+NXcG3qUWlDW2pxYZ3h7os/Giz7gX0PREouTALswgly
	 xTdT/kH1JOdlUOHggvtEBp1hE0HsN5p0xU48GeYagM2tcCqalacVownrNC2FqCIKZR
	 ikm0Crz/lRhg8RCZIK2xcyqljI4CDO1GJtfntwmP0MrlWvWA7v8YpAaCPP5Ey7izuO
	 BEyhldI5vyeMg==
Public Key DNS Lookup

Building DNS Query for mail._domainkey.m1-1.ephec-ti.be
Retrieved this publickey from DNS: v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAme2ToG3Bd8/bsM4jBs+05/JvyWNMEfoezcz0n2AU4/SeGOwRN+U5rENiH1ifjxuNlsIkvuF/sQCQTID122nSkxQ1U+PUVbcirlT0oWjvLE+tzkusrWqH2zvkVft8T8Au7+0cTqy9YNEBJdguInpxf9su1a6MyY+gSVobDiLkoEcRjfkNgpA7jlymoCkxbLHDb6FjIksuFwQP/l9uRxU82h3ICBqGXg2m4Fr/A0iv9lOfF42cIj/JNDnhCOHRXhsBxwG7xBD9K6HSWDKr0YS7SrrrQnvRNG4FvDXcimLhcFQhXao8WNhYOUB11XQqmMD21TA9oQwXgedw/MOYbvCkWwIDAQAB
Validating Signature

result = pass
Details: 
```


### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  

Voici le DMARC obtenu : `_dmarc.m1-1.ephec-ti.be. IN TXT "v=DMARC1; p=quarantine; rua=mailto:postmaster@m1-1.ephec-ti.be; ruf=mailto:postmaster@m1-1.ephec-ti.be; sp=reject; ri=86400"`

![image](https://github.com/user-attachments/assets/75c2a5fb-9114-46d1-84ae-f5ef4ccf6b4e)

![image](https://github.com/user-attachments/assets/745be295-79cd-45d3-aae4-c095ecd3cde8)

- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

```
SpamAssassin Score: 0.207
Message is NOT marked as spam
Points breakdown: 
 0.0 RCVD_IN_VALIDITY_SAFE_BLOCKED RBL: ADMINISTRATOR NOTICE: The
                            query to Validity was blocked.  See
                            https://knowledge.validity.com/hc/en-us/articles/20961730681243
                             for more information.
                            [54.36.181.67 listed in sa-accredit.habeas.com]
 0.0 URIBL_ZEN_BLOCKED_OPENDNS ADMINISTRATOR NOTICE: The query to
                            zen.spamhaus.org was blocked due to usage
                            of an open resolver. See
                            https://www.spamhaus.org/returnc/pub/
                            [URIs: ephec-ti.be]
 0.0 URIBL_DBL_BLOCKED_OPENDNS ADMINISTRATOR NOTICE: The query to
                            dbl.spamhaus.org was blocked due to usage
                            of an open resolver. See
                            https://www.spamhaus.org/returnc/pub/
                            [URIs: ephec-ti.be]
 0.0 RCVD_IN_ZEN_BLOCKED_OPENDNS RBL: ADMINISTRATOR NOTICE: The query
                             to zen.spamhaus.org was blocked due to
                            usage of an open resolver. See
                            https://www.spamhaus.org/returnc/pub/
                            [54.36.181.67 listed in zen.spamhaus.org]
 0.0 RCVD_IN_DNSWL_BLOCKED  RBL: ADMINISTRATOR NOTICE: The query to
                            DNSWL was blocked.  See
                            http://wiki.apache.org/spamassassin/DnsBlocklists#DnsBlocklists-dnsbl-block
                             for more information.
                            [54.36.181.67 listed in list.dnswl.org]
 0.0 SPF_HELO_NONE          SPF: HELO does not publish an SPF Record
 0.1 DKIM_SIGNED            Message has a DKIM or DK signature, not necessarily
                            valid
 0.1 DKIM_INVALID           DKIM or DK signature exists, but is not valid
 0.0 TVD_SPACE_RATIO        No description available.
```

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  

Pour activer SpamAssassin, il faut passer la variable d'env `ENABLE_SPAMASSASSIN=` à 1. (Sauvegarder le fichier et redémarrer le container)

- Validez son fonctionnement via la réception d'un email valide

Voila un mail valide.

```
X-Mozilla-Status: 0001
X-Mozilla-Status2: 00000000
Return-Path: <clement.vier@gmail.com>
Delivered-To: clement@m1-1.ephec-ti.be
Received: from mail.m1-1.ephec-ti.be
	by mail.m1-1.ephec-ti.be with LMTP
	id AbsPA6WM92fDCAAAmXOBqQ
	(envelope-from <clement.vier@gmail.com>)
	for <clement@m1-1.ephec-ti.be>; Thu, 10 Apr 2025 09:17:25 +0000
Received: from localhost (localhost [127.0.0.1])
	by mail.m1-1.ephec-ti.be (Postfix) with ESMTP id F22C96E0C0
	for <clement@m1-1.ephec-ti.be>; Thu, 10 Apr 2025 09:17:24 +0000 (UTC)
Authentication-Results: mail.m1-1.ephec-ti.be; dmarc=pass (p=none dis=none) header.from=gmail.com
Authentication-Results: mail.m1-1.ephec-ti.be;
	dkim=pass (2048-bit key; unprotected) header.d=gmail.com header.i=@gmail.com header.a=rsa-sha256 header.s=20230601 header.b=P5b4aNxW;
	dkim-atps=neutral
Received-SPF: Pass (mailfrom) identity=mailfrom; client-ip=209.85.219.175; helo=mail-yb1-f175.google.com; envelope-from=clement.vier@gmail.com; receiver=m1-1.ephec-ti.be 
Received: from mail-yb1-f175.google.com (mail-yb1-f175.google.com [209.85.219.175])
	by mail.m1-1.ephec-ti.be (Postfix) with ESMTPS id 19F8D6DFCF
	for <clement@m1-1.ephec-ti.be>; Thu, 10 Apr 2025 09:17:23 +0000 (UTC)
Received: by mail-yb1-f175.google.com with SMTP id 3f1490d57ef6-e6405b5cd9bso546793276.1
        for <clement@m1-1.ephec-ti.be>; Thu, 10 Apr 2025 02:17:23 -0700 (PDT)
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
        d=gmail.com; s=20230601; t=1744276636; x=1744881436; darn=m1-1.ephec-ti.be;
        h=to:subject:message-id:date:from:mime-version:from:to:cc:subject
         :date:message-id:reply-to;
        bh=mqydsxBWE4cosh0xsUPb1LkxWqByjKyfRqJyR3psb30=;
        b=P5b4aNxWV+XKdXfyW1fZ1vFh9cA5fMeNf70J2NQ073uoOQC1wx2QcV4WPf+G//yujA
         OL4lubh1kwVdjl4iwOVKtUvCFhw5KKBvmbzHEnw1iDf1ZXKC+skz6b/2m4QfjrTgxaE2
         g+PWWtIDg6uGe1BiykvEaLTn1lWN9BjdjnwhW4d+p1yL1qnJvBm25jv7yisheUfO19Dg
         5Zn15VDpGL6HaCMLGAq8Ab07NPRg+06nXy4xLjfevqzYArcHPqhsCrv6JKJk3ivcqT4m
         qmr3UC5deNE8ffuDreBbp8dbgLGJVq1WsrCXCiCkD0tNbu7huWLHT9MWkvU33Cfea6EK
         S9Jg==
X-Google-DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
        d=1e100.net; s=20230601; t=1744276636; x=1744881436;
        h=to:subject:message-id:date:from:mime-version:x-gm-message-state
         :from:to:cc:subject:date:message-id:reply-to;
        bh=mqydsxBWE4cosh0xsUPb1LkxWqByjKyfRqJyR3psb30=;
        b=km/W87txFSJgVGPm5EHU9RCGHbCCyMQT0w1KvE9NI0yi6uJJFV/fr4gMPHQ27hidqR
         WPZZqR0S0il8WKbK12b1Jo1VjyNytvMuvU9Cj/Ttb+ZXAuk7tp2/EWslO6SHYaq4E0mj
         MG7DDhVnUDRTlVRvoLUGWKgZxU9T47ckyzGgnwjVsmh1MG8CR+Hs/w9bk2MH8aMribGD
         uYo6U9yXm7cYrsPyhzlEh5FvY4TgdaF6Ox5ITZD3VpoJON4WakPoR+/Iq2pmvNAh7Vs8
         EPQ58d5F7FFlA+EuNAUw54R4++lDbhOpr3RJQrYyMnuwy/qQsKqB40GVAC9ohPjTiqMh
         eLlQ==
X-Gm-Message-State: AOJu0YzUUYQDTmDzA3joiCiGS49xpo901kQdIbf+sCoEEBmaDcFS+sWQ
	VI/h1ziM4ICaFHUGTPR74vhY22ODWPMyZ+z8dKMhIj9CwGWnPabS1YW5kRp1dJqkp6FUUe0XUpl
	Pa7ZrSXWC0AuUNWNdghIcN6njhc/Ptw==
X-Gm-Gg: ASbGncs9quwLq0BBF2i+ghWwt8lcJ9LL/mkribhoqTUFOl3WiilwZNP9romnJTl1xWy
	WxZYvOVV6v51DRWOCF70GD+lNJf7kNxmjFHGOx6T1CFyPQsIfk/+Em/TbXZPD30uKJJ6s1B3Ew3
	dUTf9BS3kdq44k6J4jz3FEaA==
X-Google-Smtp-Source: AGHT+IGGLcpSNKtPifUFzxWJOEGJo2fr4HWdxUQT7bztQnD8GFdic/buWvcm59Us8aARSsBMezCN4AaMx+aZUEP1rug=
X-Received: by 2002:a05:6902:110f:b0:e57:3e83:517e with SMTP id
 3f1490d57ef6-e703e6a5edcmr3096432276.5.1744276636480; Thu, 10 Apr 2025
 02:17:16 -0700 (PDT)
MIME-Version: 1.0
From: =?UTF-8?B?Q2zDqW1lbnQgVi4=?= <clement.vier@gmail.com>
Date: Thu, 10 Apr 2025 11:17:06 +0200
X-Gm-Features: ATxdqUEQhFOGdc-DKIbBQVCmXne93UZgFGa_mH4QE-ROLjtXBdEwAZfF4XJikIM
Message-ID: <CA+jiFHaJ2F5QMr8jxVhsuLzJcNy=LKf913fpbZMnSVBfjw_DHg@mail.gmail.com>
Subject: Test mail valide
To: clement@m1-1.ephec-ti.be
Content-Type: multipart/alternative; boundary="0000000000004ec1500632690d7f"

--0000000000004ec1500632690d7f
Content-Type: text/plain; charset="UTF-8"
Content-Transfer-Encoding: quoted-printable

Bonjour,
Ceci est un mail valide
Bien =C3=A0 toi
Cl=C3=A9ment

--0000000000004ec1500632690d7f
Content-Type: text/html; charset="UTF-8"
Content-Transfer-Encoding: quoted-printable

<div dir=3D"ltr">Bonjour,<div>Ceci est un mail valide</div><div>Bien =C3=A0=
 toi=C2=A0</div><div>Cl=C3=A9ment</div></div>

--0000000000004ec1500632690d7f--
```

- Validez son fonctionnement via la réception d'un email suspect

Voila les paramètre d'en-tête relatif à SpamAssassin après la réception d'un mail douteux.

```
X-Spam-Flag: YES
X-Spam-Score: 995.087
X-Spam-Level: ****************************************************************
X-Spam-Status: Yes, score=995.087 tagged_above=2 required=6.31
 tests=[DKIM_SIGNED=0.1, DKIM_VALID=-0.1, DKIM_VALID_AU=-0.1,
 DKIM_VALID_EF=-0.1, FREEMAIL_FROM=0.001, GTUBE=1000, HTML_MESSAGE=0.001,
 RCVD_IN_DNSWL_BLOCKED=0.001, RCVD_IN_MSPIKE_H2=-1,
 RCVD_IN_VALIDITY_CERTIFIED=-3, RCVD_IN_VALIDITY_RPBL=1.284,
 RCVD_IN_VALIDITY_SAFE=-2, SPF_HELO_NONE=0.001, SPF_PASS=-0.001]
 autolearn=no autolearn_force=no
```

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  