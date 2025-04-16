# TP8 :  Docker Swarm & High availability


# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement.  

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

## Réponses aux questions

- Comment changer le type d'un node? 

Pour promouvoir un worker au rang de manager, il faut encoder cette commande : 
 
``docker node promote <nom_du_node>``

Si un worker avait pour nom worker1, la commande serait donc ``docker node promote worker1``.

Pour rétrograder un manager au rang de worker, il faut utiliser cette commande :  


``docker node demote <nom_du_node>``

Si un manager avait pour nom manager1, la commande serait ``docker node demote manager1``.

- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 

1)``docker node ls``, très importante puisqu'elle permet d'afficher la liste des nœuds

2)``docker node rm <nom du noeud>``, très importante également puisqu'elle permet de supprimer un noeud

3)``docker swarm init``, qui permet de lancer le swarm sur le nœud avec le rôle de manager

4)``docker node inspect``, qui permet d'inspecter un noeud plus en détail

- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?
- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 
- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

