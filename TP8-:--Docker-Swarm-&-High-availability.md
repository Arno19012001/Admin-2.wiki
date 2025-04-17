# TP8 :  Docker Swarm & High availability


# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement.  

## 1.1. Construire votre image docker

1)Pour commencer, nous avons créé une DockerFile : 

```
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/
```

Ainsi qu'un simple fichier index.html (https://github.com/Arno19012001/Admin-2/blob/main/swarm/web/index.html)

2) Nous avons crée une image sur la machine de Clément Vier grâce à la commande : 

``docker build -t clemoudo/admin2:web-0.1``

Nous l'avons push sur le docker hub grâce à la commande : 

``docker push clemoudo/admin2:web-0.1``

Pour les deux autres machines nous avons utilisé cette commande pour l'installer :  

``docker pull clemoudo/admin2:web-0.1``

3) Ensuite nous avons lancé le container grâce à la commande :  
 
``docker run -d --name test_tp8 -p8000:80 clemoudo/admin2:web-0.1``


# 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  

![image](https://github.com/user-attachments/assets/d799055d-b6b7-4ae7-a2f6-28519732d6f2)


## 2.1. Initialisation

1) Sur le premier VPS nous commencons avec la commande : 

``docker init swarm``

Cette commande nous renvoie : 

```
clement@vps-clement:~/workflow/admin/swarm$ docker swarm init
Swarm initialized: current node (pybbvkn6h83sohcfdlq24jzik) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-3fsa4lqzuxkgfm4oefcypwajwnarhfkshubztsh6ya4pxyekkp-ap3zaka7ug9lciioviwseqrvx 54.36.181.67:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

Pour rejoindre ce Docker Swarm pour les deux autres machines, il faut faire cette commande : 

``docker swarm join --token SWMTKN-1-3fsa4lqzuxkgfm4oefcypwajwnarhfkshubztsh6ya4pxyekkp-ap3zaka7ug9lciioviwseqrvx 54.36.181.67:2377``

Comme on peut le voir sur ce screenshot ci-dessous, nous avons bien rejoins le Docker Swarm 

![image](https://github.com/user-attachments/assets/093f3ed0-14e3-4c0d-b74d-5c2a1cff7eac)

## 2.2. Gestion des Node

```
$ docker node promote vps-liam
Node vps-liam promoted to a manager in the swarm.
```

**Attention**, Nous avons rencontré un problème à cette étape car les ports nécessaires à la communication de docker swarm n'étaient pas autoriseés dans le firewall.
Voici les commandes à effectuer avec ufw

```
sudo ufw allow 2377/tcp
sudo ufw allow 7946/tcp
sudo ufw allow 7946/udp
sudo ufw allow 4789/udp
```

![image](https://github.com/user-attachments/assets/db20b87c-7c00-4203-8b43-8e5122cb0ee2)

## 2.3. Docker Service

```
$ docker service create --name web -p 8080:80 --replicas 2 clemoudo/admin2:web-0.1
arqfrbo17qpuoimmir7oxb0li
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service arqfrbo17qpuoimmir7oxb0li converged
```

```
$ docker service ls
ID            NAME      MODE         REPLICAS   IMAGE                     PORTS
arqfrbo17qpu   web       replicated   2/2        clemoudo/admin2:web-0.1   *:8080->80/tcp
```

```
$ docker service inspect --pretty web

ID:             arqfrbo17qpuoimmir7oxb0li
Name:           web
Service Mode:   Replicated
 Replicas:      2
Placement:
UpdateConfig:
 Parallelism:   1
 On failure:    pause
 Monitoring Period: 5s
 Max failure ratio: 0
 Update order:      stop-first
RollbackConfig:
 Parallelism:   1
 On failure:    pause
 Monitoring Period: 5s
 Max failure ratio: 0
 Rollback order:    stop-first
ContainerSpec:
 Image:         clemoudo/admin2:web-0.1@sha256:b1967cb1b5529ffa9bbacf9ac7d6c193429f31da40c32a6f5fcc1d7b49551291
 Init:          false
Resources:
Endpoint Mode:  vip
Ports:
 PublishedPort = 8080
  Protocol = tcp
  TargetPort = 80
  PublishMode = ingress

```

```
$ docker service ps web
ID             NAME      IMAGE                     NODE       DESIRED STATE   CURRENT STATE            ERROR     PORTS
2nytoubjde1d   web.1     clemoudo/admin2:web-0.1   vps-arno   Running         Running 19 minutes ago
fmnal76lg4m4   web.2     clemoudo/admin2:web-0.1   vps-liam   Running         Running 19 minutes ago
```

```
$ docker service scale web=3
web scaled to 3
overall progress: 3 out of 3 tasks
1/3: running   [==================================================>]
2/3: running   [==================================================>]
3/3: running   [==================================================>]
verify: Service web converged
$ docker service ps web
ID             NAME      IMAGE                     NODE          DESIRED STATE   CURRENT STATE            ERROR     PORTS
2nytoubjde1d   web.1     clemoudo/admin2:web-0.1   vps-arno      Running         Running 21 minutes ago
fmnal76lg4m4   web.2     clemoudo/admin2:web-0.1   vps-liam      Running         Running 21 minutes ago
71rgmg8q4cya   web.3     clemoudo/admin2:web-0.1   vps-clement   Running         Running 21 seconds ago
```

```
$ docker service update --image=clemoudo/admin2:web-0.1 web
web
overall progress: 3 out of 3 tasks
1/3: running   [==================================================>]
2/3: running   [==================================================>]
3/3: running   [==================================================>]
verify: Service web converged
```

Nous allons faire un test pour vérifier que le Docker Swarm fonctionne correctement en coupant le Docker sur la machine vps-arno.

Voici les résultats que nous avons obtenus, le tout avec la commande : `docker service ps web`

```
$ docker service ps web
ID             NAME        IMAGE                     NODE          DESIRED STATE   CURRENT STATE            ERROR     PORTS
u25yz0j90ldg   web.1       clemoudo/admin2:web-0.1   vps-clement   Running         Running 13 seconds ago
2nytoubjde1d    \_ web.1   clemoudo/admin2:web-0.1   vps-arno      Shutdown        Running 26 minutes ago
fmnal76lg4m4   web.2       clemoudo/admin2:web-0.1   vps-liam      Running         Running 26 minutes ago
71rgmg8q4cya   web.3       clemoudo/admin2:web-0.1   vps-clement   Running         Running 4 minutes ago
```
On peut voir dans ces résultats que lorsque Docker est stoppé sur le vps-arno, l'instance qui tournait dessus est automatiquement relancée, cette fois ci sur la machine vps-clement.

```
$ docker ps
CONTAINER ID   IMAGE                                                COMMAND                  CREATED         STATUS                PORTS                                                                                                                                                                                                                                 NAMES
4fd7528794e9   clemoudo/admin2:web-0.1                              "/docker-entrypoint.…"   2 minutes ago   Up 2 minutes          80/tcp                                                                                                                                                                                                                                web.1.u25yz0j90ldg85irh192k3m0x
108c4699034e   clemoudo/admin2:web-0.1                              "/docker-entrypoint.…"   6 minutes ago   Up 6 minutes          80/tcp                                                                                                                                                                                                                                web.3.71rgmg8q4cyaqfboxmugdrdp9
```

## Réponses aux questions

- Comment changer le type d'un node? 

Pour promouvoir un worker au rang de manager, il faut encoder cette commande : 
 
``docker node promote <nom_du_node>``

Si un worker avait pour nom vps-arno, la commande serait donc ``docker node promote vps-arno``.

Pour rétrograder un manager au rang de worker, il faut utiliser cette commande :  


``docker node demote <nom_du_node>``

Si un manager avait pour nom vps-clement, la commande serait ``docker node demote vps-clement``.

- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 

1)``docker node ls``, très importante puisqu'elle permet d'afficher la liste des nœuds

2)``docker node rm <nom du noeud>``, très importante également puisqu'elle permet de supprimer un noeud

3)``docker node inspect``, qui permet d'inspecter un noeud plus en détail

- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?
Sur le vps-arno ainsi que sur le vps-liam. Pour trouver cela, nous avons effectué la commande : ``docker service ps web``.

![image](https://github.com/user-attachments/assets/dc85639d-9a64-4c71-a4ec-b27fa62efbf5)

- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 

Sur le port 8080.On peut le voir grâce à la commande ``docker service ls``.
- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?
Si on stoppe un node qui faisait tourner une instance, celle-ci se lance automatiquement sur un autre node du cluster.

# 3. DNS Round robin

Documentez la mise en œuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation. 

Pour commencer nous avons ajouté plusieurs enregistrements A qui pointent vers le même FQDN dans notre zone DNS :

```
; docker swarm
docker  150     IN      A       54.36.181.67    ; vps-clement
docker  150     IN      A       54.36.183.189   ; vps-arno
docker  150     IN      A       54.36.182.98    ; vps-liam
``` 

Nous testons l’accès http://docker.m1-1.ephec-ti.be:8080 ; si l’un des VPS est éteint, un autre IP(sélectionnée aléatoirement) prend le relais, autorisant toujours l’accès au service.

![image](https://github.com/user-attachments/assets/6f67d40b-38a8-4ce3-913d-d9d5ce3bc4fe)

> **Attention** cette solution est déprécié car ce n’est pas du load balancing intelligent, juste une rotation d'IP.

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

