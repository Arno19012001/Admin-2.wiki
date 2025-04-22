# Commandes utiles : 

```
docker stack deploy -c docker-compose.yml <votre_stack>
```

### Expliquez pourquoi l’utilisation de la directive ```build``` ne convient pas dans le contexte Docker Swarm ?

L’utilisation de la directive ```build``` dans un fichier ```docker-compose.yml``` n’est pas adaptée au contexte de Docker Swarm, car Swarm ne construit pas les images, il les déploie. Lorsqu’on utilise ```docker stack deploy``` pour déployer une application avec Swarm, toutes les images doivent déjà être disponibles (localement ou sur un registre Docker), car cette commande ne prend pas en charge la directive ```build```.

Par conséquent, la bonne pratique consiste à d’abord construire l’image Docker localement (ou via une pipeline CI/CD), puis à la pousser vers un registre Docker. Ensuite, dans le fichier ```docker-compose.yml```, on doit utiliser la directive ```image ```pour référencer cette image, afin que tous les nœuds du cluster puissent y accéder et la déployer correctement.