# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

VPS de Clément pour le service DNS et web.

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

Fichier de config : `/etc/nginx/nginx.conf`
Fichiers html : `/var/www/html/www`

# 1. Configuration de base d'un serveur web

- Pour lancer le container DNS : `docker run -d --name=dns -p53:53/tcp -p53:53/udp mon_dns`
- Pour lancer le container web : `docker run -d --name=web -p80:80 -v $(pwd)/www:/var/www/html/www mon_web`

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site

Voir fichiers [web](https://github.com/Arno19012001/Admin-2/tree/main/web)

Config de base pour nginx : 
```
events {
}
http {
	server {
	    listen 80;
	    server_name www.m1-1.ephec-ti.be;
	    index index.html;
	    root /var/www/html/www/;
	}
}
```

- le Virtual Hosting

Ajout de la deuxième page via le Virtual Hosting : 
```
events {
}
http {
	server {
	    listen 80;
	    server_name www.m1-1.ephec-ti.be;
	    index index.html;
	    root /var/www/html/www/;
	}
	server {
            listen 80;
            server_name blog.m1-1.ephec-ti.be;
            index blog.html;
            root /var/www/html/www/;
        }
}
```

Ajout d'un RR CNAME pour le serveur `blog` : 
```
$ORIGIN m1-1.ephec-ti.be.
$TTL 86400

@       IN      SOA     ns.m1-1.ephec-ti.be.    hostmaster.ns.m1-1.ephec-ti.be. (
                        2025032401   ; Numéro de série (format YYYYMMDDNN)
                        3600         ; Rafraîchissement (1 heure)
                        1800         ; Requête de mise à jour (30 minutes)
                        1209600      ; Expiration (2 semaines)
                        86400  )     ; Minimum TTL (1 jour)


        IN      NS      ns.m1-1.ephec-ti.be.


ns      IN      A       54.36.181.67
www     IN      A	54.36.181.67
blog	IN	CNAME	www
```

**Attention** : lors de la modification du fichier de zone `m1-1.zone` du serveur DNS, il ne faut pas oublier de changer la date de modification.

- la configuration des logs. 

Fichier de config `nginx.conf` : 
```
events {
}
http {
        log_format log_per_virtualhost  '[$host] $remote_addr [$time_local]  $status '
                                        '"$request" $body_bytes_sent';

        access_log /dev/stdout log_per_virtualhost;

        server {
            listen 80;
            server_name www.m1-1.ephec-ti.be;
            index index.html;
            root /var/www/html/www/;
        }
        server {
            listen 80;
            server_name blog.m1-1.ephec-ti.be;
            index blog.html;
            root /var/www/html/www/;
        }
}
```

Après le chargement de la page `www.m1-1.ephec-ti.be` et `blog.m1-1.ephec-ti.be`, on peut voir que les logs des deux Virtual Host sont bien distincts.

![image](https://github.com/user-attachments/assets/819d4fc8-97a0-42fe-a766-f2190b1aeab0)
![image](https://github.com/user-attachments/assets/8ab157aa-72bf-4c64-8b94-bd18fef0ead7) \
![image](https://github.com/user-attachments/assets/cfdf4360-4c3a-487a-8e0c-b2365dd12b9a)

Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   


# 2. Site web dynamique

- Documentez la mise en œuvre de votre site web dynamique.  

## 2.1. Installation de la DB
### 2.1.1. Premier test de MariaDB

Lancement d'un container MariaDB : `docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass --rm -d mariadb` \
Installation du client MariaDB sur le VPS : `sudo apt install mariadb-client` \
Connecter le logiciel client au serveur MariaDB via TCP (port 3306) : `mysql -h <IP du container mariaDB> -u root -p` \
Commande pour récupérer l'adresse ip du container : `docker container inspect mariadbtest | grep IP` 

### 2.1.2. Ajouter du contenu à la base de données

Une fois connecté à la DB, voici la commande pour créer une base de données : `CREATE DATABASE woodytoys;` \
Voir le fichier qui contient les commandes pour la création de la table et l'ajout des données : [woodytoys.sql](https://github.com/Arno19012001/Admin-2/blob/main/mariadb/woodytoys.sql) \
Exécuter ensuite ces commandes SQL pour envoyer le contenu du fichier sur le flux `stdin` de votre serveur MariaDB : `mysql -h <IP du container MariaDB> -u root -pmypass < woodytoys.sql` \
Ensuite, après s'être reconnecté à la db, exécuter ces commandes pour vérifier l'ajout des données : 

![image](https://github.com/user-attachments/assets/8a8380c3-1367-4a5b-ab50-33f53b973276)

**Attention**, cette configuration n'est pas sécurisée.

## 2.2. Premier script PHP

Créer un [Dockerfile](https://github.com/Arno19012001/Admin-2/blob/main/php/Dockerfile) et générer l'image correspondante. \
Ajouter dans le répertoire du Virtual Host le fichier [products.php](https://github.com/Arno19012001/Admin-2/blob/main/php/products.php). \
Lancer le container php avec un bind mount vers le fichier de Virtual Host : `docker run --name php --rm -d --mount type=bind,source=/home/clement/workflow/web/www,target=/var/www/html/www mon_php` \
Récupérer l'adresse ip du container php : `docker inspect php | grep IP` \
Modification de [nginx.conf](https://github.com/Arno19012001/Admin-2/blob/main/web/nginx.conf)

Remplacer le volume www par un bind mount.\
Nouveau `nginx.conf` : 
```
events {
}
http {
        log_format log_per_virtualhost  '[$host] $remote_addr [$time_local] $status'
					'"$request" $body_bytes_sent';

        access_log /dev/stdout log_per_virtualhost;

        server {
                listen 80;
                server_name www.m1-1.ephec-ti.be;
                index index.html;
                root /var/www/html/www/;
                location ~* \.php$ {
                        fastcgi_pass 172.17.0.5:9000;
                        include fastcgi_params;
                        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
		}
        }
}
```
Reconstruire l'image `mon_web` et lancer le container : `docker run -p80:80 --name web --mount type=bind,source=/home/clement/workflow/web/www,target=/var/www/html/www -d mon_web` \
Relancer le container `php` : `docker run --name php -d --mount type=bind,source=/home/clement/workflow/web/www,target=/var/www/html/www mon_php`
```
<html>
<style>
  table,
  th,
  td {
     padding: 10px;
     border: 1px solid black;
     border-collapse: collapse;
  }
</style>

<head>
<title>Catalogue WoodyToys</title>
</head>

<body>
<h1>Catalogue WoodyToys</h1>

<?php
$dbname = getenv('MARIADB_DATABASE');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');
$dbhost = getenv('MARIADB_HOST');
$connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
mysqli_select_db($connect,$dbname) or die("Could not open the database '$dbname'");
$result = mysqli_query($connect,"SELECT id, product_name, product_price FROM products");
?>

<table>
<tr>
  <th>Numéro de produit</th>
  <th>Descriptif</th>
  <th>Prix</th>
</tr>

<?
while ($row = mysqli_fetch_array($result)) {
  printf("<tr><th>%s</th> <th>%s</th> <th>%s</th></tr>", $row[0], $row[1],$row[2]);
}
?>

</table>
</body>
</html>
```

## 2.4. Docker Compose

[docker-compose.yml](https://github.com/Arno19012001/Admin-2/blob/main/docker-compose.yml)

Pour lancer le docker compose : `docker compose up -d`\
Pour l'arrêter : `docker compose down`\
**Attention** ces commandes doivent être exécutées au même emplacement que le fichier docker-compose.yml avec le dossier [www](https://github.com/Arno19012001/Admin-2/tree/main/www) aussi présent à cet emplacement.

- Rédigez une procédure de validation et les scenario qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  