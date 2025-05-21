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

`ls -l /etc/letsencrypt/live/www.m1-1.ephec-ti.be/`

On y voit ces fichiers :
- cert.pem → Certificat SSL principal
- chain.pem → Chaîne intermédiaire (signée par Let’s Encrypt)
- fullchain.pem → Certificat + chaîne intermédiaire (utilisé par Nginx)
- privkey.pem → Clé privée

Un certificat Let's Encrypt est composé d’au moins 3 parties : 
- Certificat du site (cert.pem)
- Chaîne intermédiaire (chain.pem)
- Clé privée (privkey.pem)

	- Où sont stockés les fichiers du certificat et de la clé privée générées par `certbot`?

`/etc/letsencrypt/live/www.m1-1.ephec-ti.be/`

>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 

`nginx -T`pour voir la configuration actuelle : 
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
# configuration file /etc/nginx/nginx.conf:
events {
}
http {
        log_format log_per_virtualhost  '[$host] $remote_addr [$time_local] $status'
                                        '"$request" $body_bytes_sent';

        access_log /dev/stdout log_per_virtualhost;

        server {
                listen 80;
                server_name www.m1-1.ephec-ti.be.;
                return 301 https://$host$request_uri;
        }
        server {
                listen 443 ssl;
                server_name www.m1-1.ephec-ti.be;
    ssl_certificate /etc/letsencrypt/live/www.m1-1.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/www.m1-1.ephec-ti.be/privkey.pem; # managed by Certbot

                index index.html;
                root /var/www/html/www/;

                location ~* \.php$ {
                        fastcgi_pass php:9000; # version pour docker compose sinon remplacer par l'adresse IP statique
                        include fastcgi_params;
                        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                }


}
        server {
                listen 80;
                server_name blog.m1-1.ephec-ti.be;
                index blog.html;
                root /var/www/html/www/;
        }

}

# configuration file /etc/nginx/fastcgi_params:

fastcgi_param  QUERY_STRING       $query_string;
fastcgi_param  REQUEST_METHOD     $request_method;
fastcgi_param  CONTENT_TYPE       $content_type;
fastcgi_param  CONTENT_LENGTH     $content_length;

fastcgi_param  SCRIPT_NAME        $fastcgi_script_name;
fastcgi_param  REQUEST_URI        $request_uri;
fastcgi_param  DOCUMENT_URI       $document_uri;
fastcgi_param  DOCUMENT_ROOT      $document_root;
fastcgi_param  SERVER_PROTOCOL    $server_protocol;
fastcgi_param  REQUEST_SCHEME     $scheme;
fastcgi_param  HTTPS              $https if_not_empty;

fastcgi_param  GATEWAY_INTERFACE  CGI/1.1;
fastcgi_param  SERVER_SOFTWARE    nginx/$nginx_version;

fastcgi_param  REMOTE_ADDR        $remote_addr;
fastcgi_param  REMOTE_PORT        $remote_port;
fastcgi_param  SERVER_ADDR        $server_addr;
fastcgi_param  SERVER_PORT        $server_port;
fastcgi_param  SERVER_NAME        $server_name;

# PHP only, required if PHP was built with --enable-force-cgi-redirect
fastcgi_param  REDIRECT_STATUS    200;
```

>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 

```
root@d03a30c0ecab:/# openssl x509 -in /etc/letsencrypt/live/www.m1-1.ephec-ti.be/fullchain.pem -text -noout
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            05:6f:f4:f9:6e:df:85:6b:e2:e3:27:a9:46:2c:22:4f:fc:c8
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: C = US, O = Let's Encrypt, CN = E5
        Validity
            Not Before: Mar 27 10:06:05 2025 GMT
            Not After : Jun 25 10:06:04 2025 GMT
        Subject: CN = www.m1-1.ephec-ti.be
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:88:3a:a7:c3:20:39:1b:88:bb:e8:07:4a:44:3e:
                    20:80:46:5c:99:17:cf:50:d9:61:d0:78:fb:a8:6a:
                    15:ce:91:d9:90:2c:5a:f4:ea:c1:0b:cc:3f:f1:b9:
                    e2:23:43:44:d5:8a:42:a1:81:11:81:99:29:9b:6d:
                    a6:b8:d4:c2:7b
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                TLS Web Server Authentication, TLS Web Client Authentication
            X509v3 Basic Constraints: critical
                CA:FALSE
            X509v3 Subject Key Identifier:
                D8:A9:95:94:64:78:CF:3F:0D:A2:06:7E:A2:36:AF:68:45:15:7E:FB
            X509v3 Authority Key Identifier:
                9F:2B:5F:CF:3C:21:4F:9D:04:B7:ED:2B:2C:C4:C6:70:8B:D2:D7:0D
            Authority Information Access:
                OCSP - URI:http://e5.o.lencr.org
                CA Issuers - URI:http://e5.i.lencr.org/
            X509v3 Subject Alternative Name:
                DNS:www.m1-1.ephec-ti.be
            X509v3 Certificate Policies:
                Policy: 2.23.140.1.2.1
            X509v3 CRL Distribution Points:
                Full Name:
                  URI:http://e5.c.lencr.org/73.crl
            CT Precertificate SCTs:
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : CC:FB:0F:6A:85:71:09:65:FE:95:9B:53:CE:E9:B2:7C:
                                22:E9:85:5C:0D:97:8D:B6:A9:7E:54:C0:FE:4C:0D:B0
                    Timestamp : Mar 27 11:04:35.680 2025 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:45:02:20:62:86:3F:E0:6E:14:D5:D6:90:FF:74:9B:
                                76:37:06:AD:E8:D8:85:15:7E:AF:FA:26:C9:42:5B:34:
                                A4:E7:EF:5F:02:21:00:98:2F:C3:57:DD:27:96:76:A8:
                                3C:CD:2A:9A:60:27:0C:B8:69:00:8E:12:84:2B:EA:94:
                                CB:BC:C3:C4:67:0E:0C
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : 13:4A:DF:1A:B5:98:42:09:78:0C:6F:EF:4C:7A:91:A4:
                                16:B7:23:49:CE:58:57:6A:DF:AE:DA:A7:C2:AB:E0:22
                    Timestamp : Mar 27 11:04:35.989 2025 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:45:02:20:58:9E:13:0C:AC:54:03:AF:BB:FD:9B:6E:
                                17:DB:5D:B7:12:3D:63:D9:BE:5E:5D:6C:53:8A:EA:7B:
                                AC:8A:AD:C3:02:21:00:FF:3D:75:03:7A:5C:39:DC:CA:
                                8C:DA:62:F9:65:A5:2A:00:53:30:3B:9B:71:EC:F6:D1:
                                58:27:02:C1:2A:6F:5C
    Signature Algorithm: ecdsa-with-SHA384
    Signature Value:
        30:65:02:31:00:f8:1d:2c:74:e5:00:1b:c9:84:6d:66:3a:8d:
        e9:93:76:38:12:34:b3:37:1d:8f:d4:8d:76:bc:0c:37:a0:ef:
        da:85:89:d7:37:da:ef:c2:cf:c5:4d:19:1d:c8:36:c5:8b:02:
        30:70:39:9f:1c:8c:0d:e6:0a:4e:6a:78:ac:48:88:99:69:22:
        23:17:b5:9d:de:d4:54:74:b5:23:17:24:dd:4e:ff:c2:cf:8c:
        da:af:fe:ff:02:8d:02:c2:d7:27:a8:c0:24
```
```
root@d03a30c0ecab:/# openssl x509 -in /etc/letsencrypt/live/www.m1-1.ephec-ti.be/fullchain.pem -text -noout | grep Issuer
        Issuer: C = US, O = Let's Encrypt, CN = E5
                CA Issuers - URI:http://e5.i.lencr.org/
```

>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 

La page n'a pas de certificat valide.


## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 

![image](https://github.com/user-attachments/assets/f5aef1c0-64bf-45e6-9877-4cfaecdc2899)

```
$ORIGIN m1-1.ephec-ti.be.
$TTL 86400

@       IN      SOA     ns.m1-1.ephec-ti.be.    hostmaster.ns.m1-1.ephec-ti.be. (
                        2025032801   ; Num  ro de s  rie (format YYYYMMDDNN)
                        3600         ; Rafra  chissement (1 heure)
                        1800         ; Requ  te de mise    jour (30 minutes)
                        1209600      ; Expiration (2 semaines)
                        86400  )     ; Minimum TTL (1 jour)


        IN      NS      ns.m1-1.ephec-ti.be.


ns              IN      A       54.36.181.67
www             IN      A       54.36.181.67
blog            IN      CNAME   www
_acme-challenge IN      TXT     9RxyB6ihVxHjztjZM4ER8Z80dnaUGivsaRj4ayc7A4w
```

![image](https://github.com/user-attachments/assets/b4f52f97-d846-407e-be15-27bab3552027)
![image](https://github.com/user-attachments/assets/3aaa5146-e1c1-4c8e-8fb6-e89d7f25ed78)

```
root@d03a30c0ecab:/# openssl x509 -noout -text -in /etc/letsencrypt/live/m1-1.ephec-ti.be/fullchain.pem
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            06:b6:4a:ad:45:9e:bb:90:37:db:6e:17:d0:02:46:be:ea:80
        Signature Algorithm: ecdsa-with-SHA384
        Issuer: C = US, O = Let's Encrypt, CN = E6
        Validity
            Not Before: Mar 28 06:56:21 2025 GMT
            Not After : Jun 26 06:56:20 2025 GMT
        Subject: CN = *.m1-1.ephec-ti.be
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:e9:2b:f3:48:61:b7:e3:82:b5:87:a1:1a:46:3d:
                    ee:ee:72:1a:a9:cc:2a:c5:7c:ef:b9:48:25:3f:0b:
                    fc:e4:d3:01:b3:fe:81:33:e3:a2:2e:2b:6d:b3:4e:
                    e0:2e:76:9a:67:d6:5f:0e:7b:3e:86:c2:0f:66:b5:
                    db:fe:16:af:4d
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                TLS Web Server Authentication, TLS Web Client Authentication
            X509v3 Basic Constraints: critical
                CA:FALSE
            X509v3 Subject Key Identifier:
                B9:81:41:BF:1E:19:4F:5F:62:59:CA:52:1A:F6:3F:72:02:42:5B:E8
            X509v3 Authority Key Identifier:
                93:27:46:98:03:A9:51:68:8E:98:D6:C4:42:48:DB:23:BF:58:94:D2
            Authority Information Access:
                OCSP - URI:http://e6.o.lencr.org
                CA Issuers - URI:http://e6.i.lencr.org/
            X509v3 Subject Alternative Name:
                DNS:*.m1-1.ephec-ti.be
            X509v3 Certificate Policies:
                Policy: 2.23.140.1.2.1
            X509v3 CRL Distribution Points:
                Full Name:
                  URI:http://e6.c.lencr.org/1.crl
            CT Precertificate SCTs:
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : A2:E3:0A:E4:45:EF:BD:AD:9B:7E:38:ED:47:67:77:53:
                                D7:82:5B:84:94:D7:2B:5E:1B:2C:C4:B9:50:A4:47:E7
                    Timestamp : Mar 28 07:54:52.045 2025 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:46:02:21:00:C1:E6:C7:93:A6:D4:D0:AA:CB:5C:9F:
                                FC:F6:C3:BC:57:AB:28:69:D5:AE:5E:A8:1A:40:B1:0A:
                                65:FC:E6:96:D6:02:21:00:FA:37:35:0A:15:93:35:71:
                                9B:90:21:F2:26:0B:E5:98:2B:FA:08:D8:D1:9D:92:E4:
                                28:80:BB:1D:9C:4E:C8:96
                Signed Certificate Timestamp:
                    Version   : v1 (0x0)
                    Log ID    : 4E:75:A3:27:5C:9A:10:C3:38:5B:6C:D4:DF:3F:52:EB:
                                1D:F0:E0:8E:1B:8D:69:C0:B1:FA:64:B1:62:9A:39:DF
                    Timestamp : Mar 28 07:54:54.039 2025 GMT
                    Extensions: none
                    Signature : ecdsa-with-SHA256
                                30:45:02:20:5B:86:D1:9E:25:BD:7D:24:59:8E:01:63:
                                F7:81:8A:12:7D:E4:5C:A7:51:D1:26:54:FF:29:5B:F2:
                                C7:96:F8:6E:02:21:00:E3:EC:9D:DB:61:8C:1C:D0:17:
                                55:1D:41:7C:CC:30:3B:51:DE:EC:1E:36:3E:01:BC:C9:
                                84:A0:17:53:E3:3F:37
    Signature Algorithm: ecdsa-with-SHA384
    Signature Value:
        30:66:02:31:00:c6:3d:86:0e:a8:10:f8:74:7b:cd:77:32:84:
        90:ae:c9:cb:f1:f1:62:4e:8c:f5:d5:be:6b:c1:2e:83:84:da:
        70:e8:f5:f2:40:8f:8f:cc:f9:ed:13:14:d2:ac:63:ba:ea:02:
        31:00:b1:e0:a3:b3:f2:ab:f0:20:df:00:80:e0:c0:8f:8d:8c:
        b5:19:e3:1a:e9:43:1e:5f:ed:a7:79:3a:1d:d0:b1:81:1b:2d:
        91:c5:7d:c9:9b:19:7a:40:2d:57:50:f5:0a:a7
```

![image](https://github.com/user-attachments/assets/c77cbb11-8ad7-41ca-a8f4-7a35c82abc51)

![image](https://github.com/user-attachments/assets/8cdcb411-843c-4c6b-83f5-7e99bc5a5b45)

## 4.4. Révocation de certificat

`certbot revoke --cert-name example.com --reason keycompromise` 