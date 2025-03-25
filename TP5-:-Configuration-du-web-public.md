# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

VPS de Clément pour le service DNS et web.

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

Fichier de config : `/etc/nginx/nginx.conf`
Fichiers html : `/var/www/html/www`

# 1. Configuration de base d'un serveur web

- Pour lancer le container DNS : `docker run -d --name=dns -p53:53/tcp -53:53/udp mon_dns`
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
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  