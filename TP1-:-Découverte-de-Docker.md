Noms des auteurs :  Arno Stärkel, Clément Vier, Liam Gerard

Date de réalisation : 6/02/2025

## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Lorsque vous exécutez la commande docker run hello-world, Docker va tenter de récupérer une image appelée hello-world depuis le registre Docker Hub, s'il ne l'a pas encore téléchargée. Si l'image n'est pas présente localement, Docker la télécharge automatiquement.

Une fois l'image téléchargée (ou si elle est déjà présente sur votre machine), Docker crée un conteneur basé sur cette image et l'exécute. Cette image hello-world est une image très simple qui contient un programme qui affiche un message de confirmation dans le terminal.

Le message contient des informations sur Docker, comme une confirmation que Docker fonctionne correctement sur votre système. Cela peut inclure des détails sur la version de Docker, un message de bienvenue, ainsi que des instructions supplémentaires pour tester si Docker est installé correctement.

En résumé, cette commande sert à vérifier que Docker est bien installé et fonctionnel en lançant un conteneur qui affiche un message de test.

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 
2. Quel est son nom ? 
3. Quel est son état ? 
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  
5. Quelle commande le container a-t-il exécuté? 
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 

Lorsque vous exécutez la commande docker container ls -a, vous obtenez une liste de tous les conteneurs, qu'ils soient en cours d'exécution ou non. Voici comment interpréter les informations pour le conteneur hello-world que vous avez précédemment lancé :

1. Identifiant du conteneur
L'identifiant du conteneur est une chaîne unique de caractères générée par Docker pour identifier le conteneur. Il est généralement une version abrégée du hash du conteneur, et il apparaîtra dans la première colonne de la sortie de la commande docker container ls -a.

2. Nom du conteneur
Le nom du conteneur est une étiquette que Docker attribue automatiquement ou que vous pouvez définir manuellement. Dans le cas du conteneur hello-world, il aura probablement un nom généré automatiquement, comme adoring_moser (ou quelque chose de similaire, car Docker attribue souvent des noms mignons ou amusants automatiquement).

3. État du conteneur
L'état du conteneur indique s'il est en cours d'exécution ou arrêté. Après avoir exécuté hello-world, l'état sera probablement "Exited" avec un code de sortie 0, indiquant que le conteneur a terminé son exécution correctement. Cela peut apparaître sous la colonne "STATUS" et ressembler à quelque chose comme : "Exited (0) 2 minutes ago".

4. Nom de l'image
Le nom de l'image utilisée pour créer le conteneur sera hello-world. Cette image provient du registre public Docker Hub. Si vous vous souvenez bien du point 1.1, l'image a été téléchargée depuis Docker Hub lorsque vous avez exécuté la commande docker run hello-world.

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

Lorsque vous tapez la commande docker image ls, vous obtenez une liste de toutes les images Docker présentes sur votre machine. Voici un aperçu des informations que vous verrez et leur lien avec ce que vous avez observé précédemment.

Informations visibles dans docker image ls
La commande docker image ls affiche les informations suivantes :

REPOSITORY : Le nom de l'image. Dans ce cas, pour l'image hello-world, cela sera hello-world.
TAG : La version de l'image. Par défaut, si aucune version spécifique n'est précisée lors du téléchargement ou de la création de l'image, le tag sera latest. Pour l'image hello-world, ce sera probablement latest.
IMAGE ID : L'identifiant unique de l'image. C'est un hash unique associé à l'image téléchargée.
CREATED : La date et l'heure de création de l'image. Par exemple, l'image hello-world a probablement été créée il y a peu de temps.
SIZE : La taille de l'image, qui indique l'espace qu'elle occupe sur votre disque dur. L'image hello-world est relativement petite.
Lien avec ce que vous avez observé précédemment
L'image hello-world que vous avez téléchargée avec la commande docker run hello-world est maintenant listée dans la sortie de docker image ls.
Elle fait partie des images disponibles localement et peut être réutilisée pour lancer de nouveaux conteneurs sans avoir à la télécharger à nouveau.
Comparaison avec l'interface graphique
Dans Docker Desktop, l'onglet "Images" affichera des informations similaires :

Nom de l'image : Vous verrez hello-world dans la liste.
Tag : Le tag latest sera également visible.
Taille : La taille de l'image sera indiquée dans l'interface graphique.
Date de création : Vous pourrez voir quand l'image a été téléchargée ou créée, bien que cela soit souvent plus simple à observer dans la ligne de commande. L'interface graphique permet également d'interagir avec les images, comme les supprimer ou en tirer de nouveaux conteneurs, de manière visuelle.
Supprimer l'image
Si vous voulez supprimer l'image hello-world pour libérer de l'espace disque, vous pouvez utiliser la commande suivante :

bash
Copier
docker image rm hello-world
Cette commande va supprimer l'image hello-world de votre machine locale. Si vous avez encore des conteneurs qui utilisent cette image, Docker vous demandera d'abord de les supprimer ou de les arrêter. Vous pouvez aussi forcer la suppression avec l'option -f (mais à utiliser avec précaution) :

bash
Copier
docker image rm -f hello-world
Conseils de gestion des images Docker
Supprimer les images inutilisées : Pour éviter de remplir votre disque avec des images dont vous n'avez plus besoin, vous pouvez régulièrement nettoyer les images inutilisées.
Commandes pratiques :
Pour supprimer toutes les images non utilisées par des conteneurs actifs :
bash
Copier
docker image prune
Pour supprimer toutes les images non utilisées, y compris celles non associées à des conteneurs arrêtés :
bash
Copier
docker image prune -a
Ces commandes vous aident à garder votre espace disque sous contrôle, en supprimant les images et les conteneurs qui ne sont plus nécessaires. 

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
4. Avec quel utilisateur êtes-vous loggé? 
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
2.  Votre container a-t'il des **ports** ouverts?  


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python