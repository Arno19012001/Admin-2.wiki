Noms des auteurs :  Arno Stärkel, Clément Vier, Liam Gerard

Date de réalisation : 6/02/2025

## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Lorsqu'on exécute la commande `docker run hello-world`, Docker va tenter de récupérer une image appelée hello-world depuis Docker Hub, s'il ne l'a pas encore téléchargée. Si l'image n'est pas présente localement, Docker la télécharge automatiquement.

Une fois l'image téléchargée, Docker crée un conteneur basé sur cette image et l'exécute. Cette image hello-world est très simple car elle contient un programme qui affiche juste un message de confirmation dans le terminal.

En résumé, cette commande sert à vérifier que Docker est bien installé et fonctionnel en lançant un conteneur qui affiche un message de test.

### 1.2.  Observer un container

Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 
2. Quel est son nom ? 
3. Quel est son état ? 
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  
5. Quelle commande le container a-t-il exécuté? 
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 

Lorsqu'on exécute la commande `docker container ls -a`, on obtient une liste de tous les conteneurs, qu'ils soient en cours d'exécution ou non. Voici comment interpréter les informations pour le conteneur hello-world qu'on a précédemment lancé :

1. Identifiant du conteneur
L'identifiant du conteneur est une chaîne unique de caractères générée par Docker pour identifier le conteneur. Il est généralement une version abrégée du hash du conteneur, et il apparaîtra dans la première colonne de la sortie de la commande `docker container ls -a`.

2. Nom du conteneur
Le nom du conteneur est une étiquette que Docker attribue automatiquement ou que vous pouvez définir manuellement. Dans le cas du conteneur hello-world, il aura probablement un nom généré automatiquement, comme 'adoring_moser' (ou quelque chose de similaire).

3. État du conteneur
L'état du conteneur indique s'il est en cours d'exécution ou arrêté. Après avoir exécuté hello-world, l'état sera "Exited" avec un code de sortie 0, indiquant que le conteneur a terminé son exécution correctement.

4. Nom de l'image
Le nom de l'image utilisée pour créer le conteneur sera hello-world. Cette image provient du registre public Docker Hub.

5. Commande exécutée par le conteneur
La commande exécutée par le conteneur sera également affichée dans la sortie de docker container ls -a. Pour l'image hello-world, elle exécutera un programme simple qui affiche le message de test et termine son exécution. Cela apparaîtra sous la colonne "COMMAND", et il peut être mentionné comme /hello, ou simplement un programme qui s'exécute et termine rapidement.

6. Interface graphique Docker Desktop
Si vous avez installé Docker Desktop, vous pouvez retrouver toutes ces informations dans l'interface graphique. Pour ce faire :

Ouvrez Docker Desktop.
Allez dans l'onglet "Containers / Apps" qui vous montre la liste des conteneurs.
Vous verrez une liste des conteneurs, y compris celui que vous venez de lancer.
Vous pourrez y voir l'identifiant du conteneur, son état (exécuté ou arrêté), le nom du conteneur, l'image utilisée, et d'autres informations, comme la commande exécutée.
L'interface graphique de Docker Desktop facilite la gestion des conteneurs et permet de voir ces informations sans avoir besoin de passer par la ligne de commande.

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque!

Lorsque vous tapez la commande `docker image ls`, vous obtenez une liste de toutes les images Docker présentes sur votre machine. Voici un aperçu des informations que vous verrez et leur lien avec ce que vous avez observé précédemment.

* REPOSITORY : Le nom de l'image. Dans ce cas, pour l'image hello-world, cela sera hello-world.
* TAG : La version de l'image. Par défaut, si aucune version spécifique n'est précisée lors du téléchargement ou de la création de l'image, le tag sera latest. Pour l'image hello-world, ce sera probablement latest.
* IMAGE ID : L'identifiant unique de l'image. C'est un hash unique associé à l'image téléchargée.
* CREATED : La date et l'heure de création de l'image. Par exemple, l'image hello-world a probablement été créée il y a peu de temps.
* SIZE : La taille de l'image, qui indique l'espace qu'elle occupe sur votre disque dur. L'image hello-world est relativement petite.

L'interface graphique affiche les mêmes informations que dans le terminal.

Si vous voulez supprimer l'image hello-world pour libérer de l'espace disque, vous pouvez utiliser la commande suivante : `docker image rm hello-world`.
Cette commande va supprimer l'image hello-world de votre machine locale. Si vous avez encore des conteneurs qui utilisent cette image, Docker vous demandera d'abord de les supprimer ou de les arrêter. Vous pouvez aussi forcer la suppression avec l'option -f (mais à utiliser avec précaution).

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 

`i` garde le stdin du container ouvert pour permettre une interaction avec lui et `t` ouvre un terminal virtuel pour interagir avec le container

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 

Ici c'est le processus bash de ubuntu qui est exécuté.

3. Dans le container, quels sont les processus présents?  Et leurs PIDs?

# ps -A
    PID TTY          TIME CMD
      1 pts/0    00:00:00 bash
      9 pts/1    00:00:00 sh
     17 pts/1    00:00:00 ps
 
4. Avec quel utilisateur êtes-vous loggé? 

root

5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 



### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

"IPAddress": "172.17.0.2"

2.  Votre container a-t'il des **ports** ouverts?  

Non

### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 

Le container à le port 80 ouvert et ce port est lié au port 80 de l'hote.

![image](https://github.com/user-attachments/assets/08d6c7b7-9d5a-4761-962f-9cb8068d7273)
![image](https://github.com/user-attachments/assets/9110bf4d-cd5e-4cf7-91aa-dd7cec03840e)


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache

Je commence par exécuter la commande `docker run -p8080:80 --name mon-apache httpd` qui créé un container à partir de l'image `httpd` avec le nom `mon-apache` et lie le port 80 du container au port 8080 de la machine hôte.
Le container s'est lancé correctement et on peut le vérifier en accédant à `localhost:8080`.

![image](https://github.com/user-attachments/assets/92a12997-fda1-4f73-9f0d-1207c9b50ee9)
![image](https://github.com/user-attachments/assets/a3b92979-0628-41ed-a5d2-3c425b583ecd)

Pour modifier la page par défaut de apache, il faut exécuter un terminal interactif avec le container. Pour ce faire j'ai exécuter la commande `docker exec -it mon-apache /bin/bash`. Une fois dans le terminal de mon container, j'ai exécuté `apt update` et ` apt install -y nano net-tools` pour avoir les outils nécessaire à la configuration de apache. Ensuite, pour trouver l'emplacement des fichiers html, j'ai fait `apachectl -S` qui m'a renvoyé cela.

![image](https://github.com/user-attachments/assets/ef2f43d0-7ec1-427d-a89d-4e5da2396df1)

On peut voir `Main DocumentRoot: "/usr/local/apache2/htdocs"` qui est le répertoire contenant les différentes pages html. J'ai par la suite remplacé le fichier index.html actuel par le miens. Ce qui donne ceci.

![image](https://github.com/user-attachments/assets/e1714f1b-a579-4bf0-9077-fc71fd1fef26)

Après cela, j'ai créé une image à partir de ces documents : [docs apache](https://github.com/Arno19012001/Admin-2/tree/main/tp1/apache)
Pour ce faire, j'ai exécuté la commande `docker build -t image-apache .` dans le répertoire contenant ces fichiers. On peut vérifier la création de l'image en exécutant `docker image ls` : 

![image](https://github.com/user-attachments/assets/cb37919d-742d-4a7d-a0f0-b4094b11fe4f)

Pour créer un container à partir de notre nouvelle image, il faut faire `docker run -p8080:80 --name mon-apache2 image-apache` et on peut vérifier son lancement en accédant à `localhost:8080`.

### 4.2. Lancer un résolveur Bind dans un container Docker

Après l'installation de l'image `ubuntu/bind9` et le lancement d'un container, j'ai testé le serveur DNS avec `nslookup google.com 127.0.0.1`

![image](https://github.com/user-attachments/assets/f4264178-8121-4402-a6c8-5987051cbdae)

Pour transformer notre résolveur en forwarder DNS vers 8.8.8.8, il faut commencer par télécharger les mises à jour et quelques outils utiles avec `apt update && apt install -y nano dnsutils net-tools`. Ensuite, il faut modifier le fichier `/etc/bind/named.conf.options` pour que le champ "forwarders" soit comme suit.

![image](https://github.com/user-attachments/assets/286c6331-bbad-4378-9885-5940cc0739c8)



1. Quelle configuration avez-vous effectuée au niveau des ports ? 

Pour lancer le container, j'ai effectué la commande `docker run -p53:53/udp -p53:53/tcp --name bind ubuntu/bind9` pour ouvrir deux ports sur la machine hôte car un serveur DNS peut fonctionner en udp comme en tcp.

2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python