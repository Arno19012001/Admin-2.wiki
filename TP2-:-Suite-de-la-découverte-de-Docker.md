# TP2 : Suite de la découverte de Docker

Noms des auteurs : Arno Stärkel, Clément Vier, Liam Gerard

Date de réalisation : 13/02/2025

## 1. Les volumes Docker

Documentez les commandes importantes de cette section. 

Commande pour créer un bind entre le sous-répertoire `html` du répertoire de travail de l'hôte avec le répertoire `/usr/share/nginx/html/` du container.

`docker run  -p 80:80 --name web --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ custom-nginx`

Note : si vous utilisez les Bind Mount pour éditer des fichiers de configuration, n’oubliez pas qu’il faut redémarrer le service correspondant pour que la modification de config soit prise en compte.

Commande pour créer un volume sur l'hôte lié au répertoire `/usr/share/nginx/html/` du container.

`docker run  -p 80:80 --name web-volume --mount source=mon-volume,target=/usr/share/nginx/html/ custom-nginx`

Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 

* Bind mount est le fait de lier un répertoire de l'hôte avec un du container. L'avantage d'utiliser un bind mount est que l'on peut directement modifier les données du container depuis le file system de l'hôte.
* Un volume est un répertoire sur l'hôte que docker utilise pour partager des données entre les containers mais ici le volume ne sera pas accessible sur la machine hôte.

Dans les deux cas les data sont stocké sur l'hôte et seront sauvegardé même après la suppressions des containers.

## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
### 2.1. Réseau par défaut

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 

* web-volume : 

![image](https://github.com/user-attachments/assets/2b698bcb-a773-408f-b77b-1eefd6951ed3)

* web-volume2 : 

![image](https://github.com/user-attachments/assets/d2261298-3eaf-472d-91fc-47af335dee14)

2. Les containers peuvent-ils se joindre via ```ping``` ? 

Oui. Ici je ping web-volume2 depuis web-volume.

![image](https://github.com/user-attachments/assets/2483f708-8e3b-4631-adea-288cfcca4b55)

3. Les containers ont-ils accès à Internet ? 

Oui. Ici je ping 1.1.1.1

![image](https://github.com/user-attachments/assets/b52068c6-f664-495a-87d8-30de57a8b6cb)

4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  

Je pense que ce n'est pas une très bonne idée car les containers ne sont pas totalement isolés l'un de l'autre.
Les avantages sont que les containers peuvent facilement communiquer entre eux et accéder à internet. C'est aussi très facile à mettre en place car c'est la configuration par défaut. Les défauts sont que l'isolation des containers n'est pas totale et que ce n'est pas très personnalisé.

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?

Il ne peut pas contacter les containers précédents mais a accès à internet.

![image](https://github.com/user-attachments/assets/b8c5a5f6-f916-4fca-8d77-1705cd388a0f)

2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

Le bridge par défauts ne permet pas de résolution DNS contrairement au bridge créé manuellement.
 
![image](https://github.com/user-attachments/assets/b297ada3-515e-4798-aa5a-b9873b217edc)

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 

On peut voir que dans Docker Desktop, les containers ont été rassemblé dans une section "tp2".

![image](https://github.com/user-attachments/assets/3b86a24a-03a3-4161-8926-2643dca91827)

Après l'exécution de `docker compose down`, les containers et réseaux lancés sont supprimé mais les volumes restent.

![image](https://github.com/user-attachments/assets/ab3b3015-c894-4a15-bda3-b83cd31f96ef)

2. Documentez les commandes importantes. 

Pour exécuter un fichier docker compose (sans voir les logs avec le mode deamon `-d`). Cela va lancer des containers (services), des réseaux et des volumes.

`docker compose up -d`

Stopper les services et réseaux lancés avec docker compose. Les volumes ne s'effacent pas pour ne pas supprimer de données critiques.

`docker compose down`

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

L'infrastructure a bien été créée et est conforme à ce qui était attendu.

![image](https://github.com/user-attachments/assets/cf5209d1-faf3-4a00-8ca2-4566eff20d2f)

Les réseaux ont bien été créé. Depuis le container A je peux accéder au B mais pas au C et depuis le B je peux accéder aux deux.

![image](https://github.com/user-attachments/assets/72c15856-ccd1-495e-880a-170128cc0df0)
![image](https://github.com/user-attachments/assets/9cf91991-4adc-4d2a-a7de-beeabd239dd1)

Le container A a bien accès au volume1 et au répertoire ./src de l'hôte.

![image](https://github.com/user-attachments/assets/bdf9a4b5-2e18-4fe5-9350-eddae2fbf764)

### 4.2. Exemple du cours théorique

![app-exemple-complet](https://github.com/user-attachments/assets/079dbcba-f4df-4e4d-97af-3e5fdfda7272)

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 

Le service web partage des données avec l'hôte via un bind mounts pour son répertoire `/app` contenant ses pages web. Cela est utile au développement car l'utilisateur n'a pas besoin d'accéder au container pour modifier le contenu de ce répertoire.
Le service de DB partage ses données avec l'hôte via un volume pour sa DB (`mysql`). Dans ce cas ci, un volume est préférable car l'utilisateur n'a pas besoin d'avoir accès aux données. Il est en revanche nécessaire de ne pas perdre les données après la suppression du container les utilisant. C'est pour cela que les données doivent être stockée sur la machine hôte directement mais ce stockage est géré par docker lui-même.

2. Quels sont les spécificités de chaque container? 

Les deux containers sont connecté en bridge sur le réseau `net` pour communiquer entre eux.
Le container du service web à son port 80 lié au port 3000 de l'hôte sur l'interface eth0.

3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

Le serveur web fonctionne car on peut accéder au site sur `localhost:3000`.

![image](https://github.com/user-attachments/assets/e07cafcc-295b-4bad-aacc-81c07d6f2cd4)

Le réseau et le volume ont bien été créé.

![image](https://github.com/user-attachments/assets/8d94521b-feb9-4436-bb0f-bbf25036bf36)

Le container web est bien connecté au réseau et le bind mounts à fonctionné.

![image](https://github.com/user-attachments/assets/b88b06ee-9584-4edc-8fbb-05e8465128ce)
![image](https://github.com/user-attachments/assets/39136bf7-b3d1-4ff3-be44-3438b76523f9)

Le container db est également bien connecté au même réseau et à un volume.

![image](https://github.com/user-attachments/assets/4b202410-0240-4257-bb02-0f6f0cd67756)
![image](https://github.com/user-attachments/assets/c1803b20-a3d9-4f0e-ba7f-587ab7bd8dfc)

Il a aussi une variable d'environnement.

![image](https://github.com/user-attachments/assets/cd3655dd-3bd0-4d29-8846-17d548322b0e)

### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 

