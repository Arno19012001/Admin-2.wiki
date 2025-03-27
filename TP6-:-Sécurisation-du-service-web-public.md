# TP6 : Sécurisation du service web public

Noms des auteurs :  Clément Vier, Liam Gérard, Arno Stärkel
Date de réalisation : 26/03/2025

# 2. Sécurisation serveur

Documentez et faites le point ici sur l'état de sécurisation de votre serveur.  

## 2.1. Mon VPS est correctement sécurisé
- La dernière mise à jour a été effectuée

![image](https://github.com/user-attachments/assets/c094df5a-7a24-4446-ae08-ec3df03dec5d)

- SSH écoute sur un autre port que celui par défaut
- On travail sur un utilisateur avec des droits restreints
- L'accès SSH à root a été désactivé
- On a installé un pare-feu ufw

![image](https://github.com/user-attachments/assets/d235486c-61e1-4e85-a79d-f65d93c21056)

![nmap](https://github.com/user-attachments/assets/89ebf6a2-72da-4acf-a351-2dba68bd886d)

- On a installé fail2ban

![image](https://github.com/user-attachments/assets/8ecc4d0b-e900-47fd-b27f-dd738e8a6b13)

- Une identification par clé a été installée

## 2.2. Images docker utilisées
Nos images sont vérifiées et publiées par des comptes vérifiés.

![image](https://github.com/user-attachments/assets/17c16b21-4b49-463d-8396-80d2c2bd0f23)

## 2.3. Seul les ports nécessaires sont publiés

![image](https://github.com/user-attachments/assets/17ac9c09-3710-4c7c-bc61-71f7957bf2e2)

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.  
- Etablissez une procédure de validation de l'isolation de la base de données.  

Ségrégation du réseau en deux pour isoler la db de notre serveur web. Effectivement, le serveur web est le plus sensible aux attaques car il est le seul avec un port exposé.

## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées
- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 

Création d'un utilisateur avec le moins de privilèges possible : 
```
USE woodytoys;
CREATE TABLE products (id mediumint(8) unsigned NOT NULL auto_increment,pro>
INSERT INTO products (product_name,product_price) VALUES ("Set de 100 cubes>
CREATE USER 'wt-user'@'php' IDENTIFIED BY '_62g70Rd4kEu';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
```

## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.  

Commande pour le backup manuel : `mysqldump -h 172.18.0.2 -P 3306 -uroot -pLSta^dM#1+JN --all-databases > ./all-databases.sql`  

## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB.\ 
`docker logs woodytoys-mariadb-1`

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  

Voici ce que renvoie cette commande `openssl x509 -noout -text -in certificate/nginx-selfsigned.crt` : 
```
Certificate:
    Data:
        Version: 1 (0x0)
        Serial Number:
            66:df:81:60:8a:ce:da:09:18:a3:46:b7:42:8c:6f:5b:1c:0a:03:d1
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: C = BE, ST = Brabant-Wallon, L = Louvain-la-Neuve, O = EPHEC, OU = TI, CN = www.m1-1.ephec-ti.be., emailAddress = c.vier@students.ephec.be
        Validity
            Not Before: Mar 26 21:44:02 2025 GMT
            Not After : Mar 26 21:44:02 2026 GMT
        Subject: C = BE, ST = Brabant-Wallon, L = Louvain-la-Neuve, O = EPHEC, OU = TI, CN = www.m1-1.ephec-ti.be., emailAddress = c.vier@students.ephec.be
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (4096 bit)
                Modulus:
                    00:a7:2c:3e:b1:cd:56:fa:a6:03:7d:14:94:c2:ca:
                    ff:d9:ec:da:ca:47:1d:5b:f5:26:b2:e2:f6:26:9a:
                    73:2b:8b:75:b2:d0:e1:92:97:e5:9c:15:47:0a:15:
                    b3:a0:2d:91:3b:87:0a:98:a6:7f:1c:1f:ca:eb:97:
                    55:08:1d:4c:ee:0e:0c:09:c6:13:64:4c:65:8f:28:
                    08:c3:b6:9a:3d:a9:29:d2:8a:3c:5c:cc:34:d8:7f:
                    9f:13:a1:50:ce:af:0d:bd:42:74:f4:b5:49:fb:75:
                    bb:22:86:91:15:88:e7:24:1a:2a:21:fc:9b:ea:94:
                    cc:ec:71:48:34:ed:f5:d7:cc:c6:f7:23:eb:64:20:
                    9a:70:9f:7d:f8:73:22:e9:bd:b5:b6:f8:0b:62:bc:
                    78:69:51:4e:82:e4:74:1a:bc:b3:ef:ce:63:c1:b3:
                    42:ab:54:be:cb:4c:63:9d:68:c9:4c:2d:a8:df:c0:
                    31:fc:13:ba:f6:a8:6a:94:4d:11:5d:b0:39:3d:e3:
                    9b:a1:5b:7c:1a:31:c1:a3:d7:c7:52:e6:9c:c1:34:
                    4d:7d:48:77:da:00:0e:30:7a:3d:3d:60:fb:bb:56:
                    08:98:8d:db:5d:6d:a6:dd:cd:4e:56:d4:58:63:65:
                    54:dc:e6:28:06:2b:ff:df:b1:79:69:17:94:80:9a:
                    45:59:fb:00:c2:a7:94:2d:b4:9a:a9:dc:be:af:1a:
                    b4:fe:18:49:1e:d2:29:31:be:0c:e1:a8:66:d0:cf:
                    f0:8b:70:f3:4b:97:a4:8d:0d:c8:fb:85:ab:ba:67:
                    53:ed:ea:37:73:46:b5:48:f9:8f:ff:93:a0:4b:55:
                    85:b4:68:58:66:00:30:4c:4d:71:b7:39:8c:25:4f:
                    0e:7b:32:b1:6b:2d:1d:33:da:17:be:b9:f0:45:de:
                    17:51:d5:27:90:f8:5e:e8:e1:72:5b:77:48:29:ea:
                    75:12:47:6c:f1:41:c8:93:f7:e8:97:a4:70:cb:09:
                    fa:d3:d8:ff:19:b4:ef:9c:ff:0b:3a:28:98:e8:03:
                    a3:68:d3:3a:9d:0d:22:a8:72:ab:83:c7:02:33:d2:
                    8b:d1:1c:41:a7:7a:be:56:dd:36:a9:eb:10:83:3f:
                    53:68:58:1c:61:2b:20:fd:6b:47:33:b0:76:7b:a4:
                    cb:8b:53:9e:d0:fd:7b:dc:62:a6:80:ca:48:26:f1:
                    0a:3d:50:7f:17:f1:47:66:b5:13:c2:5f:d7:87:f9:
                    93:e9:6c:d1:ae:90:6e:5d:f1:da:b8:ee:fa:fd:c9:
                    75:8f:02:38:b4:58:ef:ed:c7:36:f3:d1:47:c8:ee:
                    8c:66:d6:81:ec:9c:10:45:c3:c3:4e:2d:a2:cc:e9:
                    13:cb:ff
                Exponent: 65537 (0x10001)
    Signature Algorithm: sha256WithRSAEncryption
    Signature Value:
        26:ad:64:22:69:6c:e6:af:50:b1:a1:82:46:99:08:85:4e:0a:
        21:40:1e:b9:fc:1e:23:d8:08:47:56:ee:73:5e:04:53:6f:44:
        3f:7c:62:b4:50:29:5e:92:5f:e0:02:ee:c0:9c:1b:fc:00:2b:
        7f:55:30:b7:2d:ac:66:49:e2:68:18:6d:7c:1b:70:f7:a4:ac:
        62:9a:2b:da:28:ab:2a:4f:0b:9e:1a:fa:1c:29:26:29:eb:43:
        1e:32:6a:15:2e:45:a5:31:f6:2a:2d:70:02:d0:92:d9:7a:69:
        49:92:a0:61:f7:c6:85:82:8e:9b:0d:df:64:98:4f:04:df:1d:
        ce:40:d7:ae:b7:d0:73:e4:94:e1:f9:39:c7:08:4c:43:62:7e:
        97:67:44:db:16:93:9c:60:f8:a3:b2:4b:ab:32:82:b8:79:62:
        61:d4:70:8d:06:0f:06:fe:7e:41:3a:c7:bd:31:e7:02:63:ce:
        e9:fa:11:68:3d:33:ba:64:88:1b:7c:11:5c:53:a8:12:0e:70:
        9b:46:83:52:04:5e:b3:21:26:eb:cf:34:b4:74:50:9e:a4:ab:
        2f:eb:c5:bc:9e:ea:b5:bc:96:85:c0:e1:ba:e3:66:b7:61:17:
        5d:fc:1b:13:f5:d3:c5:38:e5:bb:90:23:41:3e:27:72:58:83:
        21:33:dd:2e:bd:ea:aa:95:1d:7d:7b:28:a8:54:00:23:ed:0d:
        59:cf:99:61:1c:85:45:3e:51:a0:1f:03:c5:ad:fc:6b:48:a0:
        09:5e:78:66:28:90:94:1e:79:fc:57:7f:a3:7d:51:a2:45:e2:
        5e:b3:a5:99:26:cb:28:e7:12:3f:66:63:98:e6:a6:7d:b3:c2:
        ff:e9:be:d6:7a:5c:69:88:55:f3:cc:aa:8e:07:a1:ef:6e:e6:
        2f:28:ec:80:22:9b:66:b4:30:e9:ca:d0:56:3f:26:2f:f0:8e:
        71:98:b5:a4:8c:4c:6d:c9:e2:58:76:cc:24:f0:ea:cf:bc:84:
        49:f1:3a:29:a9:1b:c4:ec:d7:33:59:79:47:4e:36:45:c7:7a:
        d1:c1:b3:77:43:99:0c:00:07:42:c0:9f:50:37:d5:81:4b:93:
        e6:ba:d7:5d:a0:4f:1c:22:f9:54:78:b4:44:de:53:97:f4:bc:
        b4:ab:6c:77:d3:2a:9d:d2:20:c7:bb:6e:9b:52:70:d7:b9:d2:
        c2:c4:95:5f:79:81:9e:c0:40:b0:fc:12:cd:09:1c:08:50:24:
        24:e1:08:9c:3f:9f:b2:8c:f5:98:ff:d8:f1:2b:f8:55:2c:75:
        ce:eb:03:dc:df:89:41:e4:36:8a:0c:d7:bf:93:bb:d8:01:17:
        5b:ca:8f:12:58:97:1b:ff
```

{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence. 

![image](https://github.com/user-attachments/assets/64652838-1326-425f-a637-95bf9e8c0066)
![image](https://github.com/user-attachments/assets/d16c4a7e-0eb3-43be-83e0-c3b351d67530)
![image](https://github.com/user-attachments/assets/6cb72b0d-56c6-4ed6-a3c5-2a22fe52b3f2)


### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  



## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  



![image](https://github.com/user-attachments/assets/cffc9ecc-b41e-49fa-8765-fafc0eac66dc)
![image](https://github.com/user-attachments/assets/d600dd33-9aae-418d-9547-994f626593de)

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 

```
{
  "identifier": {
    "type": "dns",
    "value": "www.m1-1.ephec-ti.be"
  },
  "status": "pending",
  "expires": "2025-04-03T09:47:44Z",
  "challenges": [
    {
      "type": "dns-01",
      "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2305868736/496182771686/T2z1Xw",
      "status": "pending",
      "token": "vCsUKVV70tHVF6g6z7hwKT-2DVeezTq5hs968QjMftw"
    },
    {
      "type": "http-01",
      "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2305868736/496182771686/KztXbw",
      "status": "pending",
      "token": "vCsUKVV70tHVF6g6z7hwKT-2DVeezTq5hs968QjMftw"
    },
    {
      "type": "tls-alpn-01",
      "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2305868736/496182771686/LPzDbA",
      "status": "pending",
      "token": "vCsUKVV70tHVF6g6z7hwKT-2DVeezTq5hs968QjMftw"
    }
  ]
}
```

	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge



	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?
>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 
>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 



## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 