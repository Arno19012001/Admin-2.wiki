# Commandes utiles : 

```
docker stack deploy -c docker-compose.yml <votre_stack>
```

### Expliquez pourquoi l’utilisation de la directive ```build``` ne convient pas dans le contexte Docker Swarm ?

L’utilisation de la directive ```build``` dans un fichier ```docker-compose.yml``` n’est pas adaptée au contexte de Docker Swarm, car Swarm ne construit pas les images, il les déploie. Lorsqu’on utilise ```docker stack deploy``` pour déployer une application avec Swarm, toutes les images doivent déjà être disponibles (localement ou sur un registre Docker), car cette commande ne prend pas en charge la directive ```build```.

Par conséquent, la bonne pratique consiste à d’abord construire l’image Docker localement (ou via une pipeline CI/CD), puis à la pousser vers un registre Docker. Ensuite, dans le fichier ```docker-compose.yml```, on doit utiliser la directive ```image ```pour référencer cette image, afin que tous les nœuds du cluster puissent y accéder et la déployer correctement.

# Découverte du service Web

Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.

Voici les logs des conteneurs lors du chargement de la page
```
front-1    | 172.18.0.5 - - [22/Apr/2025:11:33:15 +0000] "GET / HTTP/1.0" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/135.0.0.0 Safari/537.36" "-"
reverse-1  | 193.190.65.65 - - [22/Apr/2025:11:33:15 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/135.0.0.0 Safari/537.36" "-"
front-1    | 172.18.0.5 - - [22/Apr/2025:11:33:15 +0000] "GET /5mo.jpg HTTP/1.0" 304 0 "http://www.m1-1.ephec-ti.be/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/135.0.0.0 Safari/537.36" "-"
reverse-1  | 193.190.65.65 - - [22/Apr/2025:11:33:15 +0000] "GET /5mo.jpg HTTP/1.1" 304 0 "http://www.m1-1.ephec-ti.be/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/135.0.0.0 Safari/537.36" "-"
reverse-1  | 2025/04/22 11:33:15 [warn] 29#29: *5 an upstream response is buffered to a temporary file /var/cache/nginx/proxy_temp/1/00/0000000001 while reading upstream, client: 193.190.65.65, server: , request: "GET /5mo.jpg HTTP/1.1", upstream: "http://172.18.0.2:80/5mo.jpg", host: "www.m1-1.ephec-ti.be"
front-1    | 172.18.0.5 - - [22/Apr/2025:11:33:15 +0000] "GET /5mo.jpg HTTP/1.0" 200 5037874 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/135.0.0.0 Safari/537.36" "-"
reverse-1  | 193.190.65.65 - - [22/Apr/2025:11:33:31 +0000] "GET /5mo.jpg HTTP/1.1" 200 5037874 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/135.0.0.0 Safari/537.36" "-"
```

La page chargée : 

![image](https://github.com/user-attachments/assets/f8ae00c3-f076-4fd8-ab16-b54985c85e91)

Les éléments chargés dans le navigateur : 

![image](https://github.com/user-attachments/assets/3baafb66-6fa2-4d8f-8dec-8e4082a710af)

Après avoir fait des requêtes : 

![image](https://github.com/user-attachments/assets/729d12d1-5d3f-4d8d-89e0-6a197111c3a1)

![image](https://github.com/user-attachments/assets/cb71676f-7bde-49f2-9973-9c4f5d6d4167)

Schéma des requêtes : 

![image](https://github.com/user-attachments/assets/0118eafd-3eb8-488b-ba68-5ff1faa681c2)
