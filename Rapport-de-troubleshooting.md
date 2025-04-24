# 1. Bug report

# ufw ne bloque pas les ports non autorisés

## Descriptif du bug

Pour sécuriser mon vps, j'ai utilisé `ufw` pour autoriser seulement l'accès aux ports que je souhaite rendre disponibles. Par défaut, `ufw` est censé bloquer toutes les requêtes entrantes (si aucune règle ne peut être appliquée). Dans mon cas, lorsque je bind un port d'un conteneur avec un de mon hôte, même si aucune règle `ufw` ne l'autorise, le port bindé sera disponible depuis l'extérieur. \
Ce problème représente une grande faille de sécurité dans mon système. C'est pour cela que j'ai absolument besoin de le résoudre.

Voici les règles `ufw` sur mon vps : 
```
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
50508/tcp                  ALLOW IN    Anywhere
53/tcp                     ALLOW IN    Anywhere
53/udp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
25/tcp                     ALLOW IN    Anywhere
143/tcp                    ALLOW IN    Anywhere
465/tcp                    ALLOW IN    Anywhere
587/tcp                    ALLOW IN    Anywhere
993/tcp                    ALLOW IN    Anywhere
50508/tcp (v6)             ALLOW IN    Anywhere (v6)
53/tcp (v6)                ALLOW IN    Anywhere (v6)
53/udp (v6)                ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
443/tcp (v6)               ALLOW IN    Anywhere (v6)
25/tcp (v6)                ALLOW IN    Anywhere (v6)
143/tcp (v6)               ALLOW IN    Anywhere (v6)
465/tcp (v6)               ALLOW IN    Anywhere (v6)
587/tcp (v6)               ALLOW IN    Anywhere (v6)
993/tcp (v6)               ALLOW IN    Anywhere (v6)
```

Pour tester mes règles, j'ai créé un conteneur `nginx` accessible à cette adresse : `http://www.m1-1.ephec-ti.be:8080` (le `http` est important car il n'est pas accessible en `https`). Sans avoir touché aux règles si dessus, je ne devrais même pas voir le port 8080 depuis l'extérieur mais je peux pourtant accéder au site sans problème.

![Image](https://github.com/user-attachments/assets/3cd0b658-43f8-44fe-99a3-0758353db4ec)

Voila mon bug. Docker semble bypasser mes règles `ufw` ce qui est un très gros problème de sécurité.

## Descriptif du système

### Infrastructure

Voici le plan de mon infrastructure : 

![Image](https://github.com/user-attachments/assets/e0eac0e5-9aa2-4413-85e3-c1d0aede4c52)

### Logiciels

(résultats de la commande `<logiciel> --version` ou pour l'os `cat /etc/debian_version`)
- debian : 12.10
- docker : Docker version 28.0.4, build b8034c0
- ufw : ufw 0.36.2

### Configurations

- [docker-compose.yml](https://github.com/Arno19012001/Admin-2/blob/main/troubleshooting/docker-compose.yml)
- [nginx.conf](https://github.com/Arno19012001/Admin-2/blob/main/troubleshooting/nginx.conf)
- [index.html](https://github.com/Arno19012001/Admin-2/blob/main/troubleshooting/www/index.html)

J'utilise cette arborescence : 
```
troubleshooting/
├── docker-compose.yml
├── nginx.conf
└── www
    └── index.html
```

## Pour reproduire le bug

### 1. ufw

Après avoir installer `ufw`, il faut l'activer sur notre hôte (avec `sudo ufw enable`) et bien vérifier les règles par défaut (avec `sudo ufw status verbose`). Le résultat devrait être le même que moi. Pour reproduire le bug, aucune règle supplémentaire n'est nécessaire.

### 2. Docker

Après avoir reproduit l'arborescence (indiqué plus haut) sur votre hôte, exécutez `docker compose up -d` pour lancer le conteneur `nginx` et binder le port 8080.

**Attention**, vous aurez peut-être besoin de modifier le `server_name` dans la config `nginx`.

## Symptômes

Depuis ma machine personnelle, j'exécute cette commande `nmap -nP 54.36.181.67` qui scanne les ports ouverts sur mon vps. \
Voici le résultat : 
```
$ nmap -nP 54.36.181.67
Warning:  You are not root -- using TCP pingscan rather than ICMP
Starting Nmap 7.94SVN ( https://nmap.org ) at 2025-04-13 12:42 CEST
Nmap scan report for 54.36.181.67
Host is up (0.046s latency).
Not shown: 992 filtered tcp ports (no-response)
PORT     STATE SERVICE
53/tcp   open  domain
80/tcp   open  http
143/tcp  open  imap
443/tcp  open  https
465/tcp  open  smtps
587/tcp  open  submission
993/tcp  open  imaps
8080/tcp open  http-proxy

Nmap done: 1 IP address (1 host up) scanned in 5.51 seconds
```

On voit bien que le port 8080 est visible bien qu'il ne soit pas accepté dans mes règles `ufw`

# 2. Analyse du problème

## 2.1. Premier symptôme

- Commande : depuis ma machine personnelle, j'exécute cette commande `nmap -nP 54.36.181.67` qui scanne les ports ouverts sur mon vps.
- Résultat obtenu : 
```
$ nmap -nP 54.36.181.67
Warning:  You are not root -- using TCP pingscan rather than ICMP
Starting Nmap 7.94SVN ( https://nmap.org ) at 2025-04-13 12:42 CEST
Nmap scan report for 54.36.181.67
Host is up (0.046s latency).
Not shown: 992 filtered tcp ports (no-response)
PORT     STATE SERVICE
53/tcp   open  domain
80/tcp   open  http
143/tcp  open  imap
443/tcp  open  https
465/tcp  open  smtps
587/tcp  open  submission
993/tcp  open  imaps
8080/tcp open  http-proxy        # ce port n'est pas sencé être visible

Nmap done: 1 IP address (1 host up) scanned in 5.51 seconds
```

- Conclusions : 
	- On voit bien que le port 8080 est visible bien qu'il ne soit pas accepté dans mes règles `ufw`
	- Le port bindé par docker bypass le firewall

## 2.2. Deuxième symptôme

- Commande : depuis un poste client sur internet, effectuer un `curl http://www.m1-1.ephec-ti.be:8080`
- Résultat obtenu : 
```
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Echec de ufw</title>
</head>
<body>
    <h1><strong>Echec de ufw</strong></h1>
    <p>Numéro de groupe : <strong>m1-1</strong></p>
</body>
</html>
```
- Conclusion : la communication passe bien jusqu'au conteneur web et je reçois bien la réponse.

## Troisième symptôme

- Commande : depuis le serveur (vps) qui héberge le conteneur, effectuez un `docker logs troubleshooting-web-1`
- Résultat obtenu : `[54.36.181.67] 20.163.15.177 [23/Apr/2025:09:23:08 +0000] 200"GET / HTTP/1.1" 301`
- Conclusion : Le conteneur reçoit la requête

## 2.4. Quatrième symptôme

- Commande : `sudo iptables -L -n -v | less`
- Résultat : on peut voir que Docker a injecté des règles dans la chaîne DOCKER qui précèdent celles de ufw
- Conclusion : Docker utilise ses propres règles iptables et insère ses chaînes avant les règles ufw.

# 3. Explication du problème 

### Le bug
Docker utilise iptables pour permettre aux conteneurs d’être accessibles de l’extérieur. Mais il le fait en dehors du contrôle de ufw, car ufw ne gère pas ces chaînes personnalisées (comme DOCKER ou DOCKER-USER) par défaut.

### Pourquoi cela cause le bug ?
Même si ufw est actif et bien configuré, les paquets peuvent être acceptés par les chaînes DOCKER avant d’être examinés par les chaînes gérées par ufw.

# 4. Correction du bug

> Note : voir ce [forum docker](https://forums.docker.com/t/docker-bypasses-ufw-security/102737) ainsi que ce [repo github](https://github.com/chaifeng/ufw-docker/blob/master/README.md#solving-ufw-and-docker-issues) qui règlent ce problème bien connu de docker. \
> La solution trouvée nécessite de ne modifier que la config de ufw, ainsi la config de docker reste inchangée et docker pourra continuer à utiliser iptables pour gérer ces réseaux. \
> Dans notre cas, je vais me contenter d'utiliser l'outils mis à disposition :  `ufw-docker`.

## 4.1. Installation de ufw-docker

Téléchargez le script : 
```
sudo wget -O /usr/local/bin/ufw-docker \
  https://github.com/chaifeng/ufw-docker/raw/master/ufw-docker
sudo chmod +x /usr/local/bin/ufw-docker
```

La commande qui suit va modifier la config de `ufw` : 
```
sudo ufw-docker install
```

Il faut ensuite redémarrer `ufw` avec :

	sudo ufw reload

<details>
	<summary><h3 style="display:inline-block;">Commandes utiles</h3></summary>

> Note : copier-coller de la page github [ici](https://github.com/chaifeng/ufw-docker/blob/master/README.md#usage)

Show help

    ufw-docker help

Check the installation of firewall rules in UFW configurations

    ufw-docker check

Update UFW configurations, add the necessary firewall rules

    ufw-docker install

Show the current firewall allowed forward rules

    ufw-docker status

List all firewall rules related to container `httpd`

    ufw-docker list httpd

Expose the port `80` of the container `httpd`

    ufw-docker allow httpd 80

Expose the `443` port of the container `httpd` and the protocol is `tcp`

    ufw-docker allow httpd 443/tcp

Expose the `443` port of the container `httpd` and the protocol is `tcp` and the network is `foobar-external-network` when the container `httpd` is attached to multiple networks

    ufw-docker allow httpd 443/tcp foobar-external-network

Expose all published ports of the container `httpd`

    ufw-docker allow httpd

Remove all rules related to the container `httpd`

    ufw-docker delete allow httpd

Remove the rule which port is `443` and protocol is `tcp` for the container `httpd`

    ufw-docker delete allow httpd 443/tcp

Expose the port `80` of the service `web`

    docker service create --name web --publish 8080:80 httpd:alpine

    ufw-docker service allow web 80
    # or
    ufw-docker service allow web 80/tcp

Remove rules from all nodes related to the service `web`

    ufw-docker service delete allow web

</details>

## 4.2. Ajout de règles ufw-docker

Pour commencer, j'ajoute le conteneur `dns` avec cette commande :

	sudo ufw-docker allow dns

Voila le résultat de la commande `sudo ufw-docker status` après l'ajout :

	$ sudo ufw-docker status
	/usr/local/bin/ufw-docker: line 7: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
	[15] 172.17.0.2 53/tcp          ALLOW FWD   Anywhere                   # allow dns 53/tcp bridge
	[16] 172.17.0.2 53/udp          ALLOW FWD   Anywhere                   # allow dns 53/udp bridge

Je vais faire de même pour les autres conteneurs qui ont besoin d'exposer publiquement leurs ports bindés.

# 5. Validation

## Procédure

Voici les différentes étapes de validation (que pour le conteneur `dns` qui est censé marcher et pour le conteneur `troubleshooting-web-1` qui n'est pas censé être visible).

Pour le `dns`
1. `dig www.m1-1.ephec-ti.be` => RR de type A dont l'ip correspond à celui de mon vps
2. `nmap -nP 54.36.181.67` => seul le port 53 en tcp et udp doit être visible depuis l'extérieur

Pour le `troubleshooting-web-1`
1. `curl http://www.m1-1.ephec-ti.be:8080` => échec de la connexion au serveur
2. `nmap -nP 54.36.181.67` => le port 8080 ne doit pas être visible
3. capture Wireshark => la connexion au port 8080 ne doit pas aboutir
4. (bonus) essai dans le navigateur => la page ne doit pas s'afficher

## Vérification

### Pour le `dns`
1. `dig www.m1-1.ephec-ti.be`
```
$ dig www.m1-1.ephec-ti.be
; <<>> DiG 9.18.30-0ubuntu0.24.04.2-Ubuntu <<>> www.m1-1.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 51003
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;www.m1-1.ephec-ti.be.          IN      A

;; ANSWER SECTION:
www.m1-1.ephec-ti.be.   86400   IN      A       54.36.181.67

;; Query time: 41 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Wed Apr 23 20:05:41 CEST 2025
;; MSG SIZE  rcvd: 65
```

2. `nmap -nP 54.36.181.67`
```
$ nmap -nP 54.36.181.67
Warning:  You are not root -- using TCP pingscan rather than ICMP
Starting Nmap 7.94SVN ( https://nmap.org ) at 2025-04-23 20:05 CEST
Nmap scan report for 54.36.181.67
Host is up (0.018s latency).
Not shown: 999 filtered tcp ports (no-response)
PORT    STATE  SERVICE
53/tcp  open   domain


Nmap done: 1 IP address (1 host up) scanned in 5.01 seconds
```

### Pour le `troubleshooting-web-1`
1. `curl http://www.m1-1.ephec-ti.be:8080`
```
$ curl http://www.m1-1.ephec-ti.be:8080
curl: (28) Failed to connect to www.m1-1.ephec-ti.be port 8080 after 130422 ms: Couldn't connect to server
```

2. `nmap -nP 54.36.181.67` => voir le résultat pour le dns [ici](#pour-le-dns)

3. Capture Wireshark

![image](https://github.com/user-attachments/assets/527012ac-f0db-4a5f-821f-71ce1616cfcb)

On peut voir ici que mon pc essaie de se connecter au port 8080 en tcp de mon vps (54.36.181.67). La connexion tcp n'aboutit pas (=> pas de réponse au [SYN]) car le port 8080 n'est plus visible ni accessible depuis l'extérieur.

4. (bonus) Essai de chargement de la page dans le navigateur
  
![Capture d'écran 2025-04-23 203734](https://github.com/user-attachments/assets/292c1146-d068-43f0-a860-ce1b847c9781)
