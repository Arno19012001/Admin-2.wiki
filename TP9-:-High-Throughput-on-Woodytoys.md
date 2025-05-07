# TP9 : High Throughput on Woodytoys

## Commandes utiles

```bash
docker stack deploy -c docker-compose.yml <votre_stack>
```

## Expliquez pourquoi l’utilisation de la directive ```build``` ne convient pas dans le contexte Docker Swarm ?

L’utilisation de la directive ```build``` dans un fichier ```docker-compose.yml``` n’est pas adaptée au contexte de Docker Swarm, car Swarm ne construit pas les images, il les déploie. Lorsqu’on utilise ```docker stack deploy``` pour déployer une application avec Swarm, toutes les images doivent déjà être disponibles (localement ou sur un registre Docker), car cette commande ne prend pas en charge la directive ```build```.

Par conséquent, la bonne pratique consiste à d’abord construire l’image Docker localement (ou via une pipeline CI/CD), puis à la pousser vers un registre Docker. Ensuite, dans le fichier ```docker-compose.yml```, on doit utiliser la directive ```image```pour référencer cette image, afin que tous les nœuds du cluster puissent y accéder et la déployer correctement.

## Découverte du service Web

Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.

Voici les logs des conteneurs lors du chargement de la page

```text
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

## Déploiement sur Swarm

Fichier build_push.sh

```bash
#!/bin/bash

set -e

repo="clemoudo/admin2"

# Fonction pour trouver la dernière version utilisée pour une image
get_latest_version() {
  image=$1
  tags=$(curl -s "https://hub.docker.com/v2/repositories/$repo/tags/?page_size=100" | jq -r '.results[].name' | grep "stack-$image-" | sed "s/stack-$image-//" | grep -E '^[0-9]+$' | sort -nr)
  latest=$(echo "$tags" | head -n 1)
  echo "${latest:-0}"
}

# Récupère la dernière version et incrémente
latest_version=$(get_latest_version "api")
version=$((latest_version + 1))

echo "📦 Building version: $version"

# Build et tag les images
docker build -t $repo:stack-api-$version api
docker tag $repo:stack-api-$version $repo:stack-api-latest

docker build -t $repo:stack-reverse_proxy-$version reverse-proxy
docker tag $repo:stack-reverse_proxy-$version $repo:stack-reverse_proxy-latest

docker build -t $repo:stack-database-$version database
docker tag $repo:stack-database-$version $repo:stack-database-latest

docker build -t $repo:stack-front-$version front
docker tag $repo:stack-front-$version $repo:stack-front-latest

# Push des images
docker push $repo:stack-api-$version
docker push $repo:stack-api-latest

docker push $repo:stack-reverse_proxy-$version
docker push $repo:stack-reverse_proxy-latest

docker push $repo:stack-database-$version
docker push $repo:stack-database-latest

docker push $repo:stack-front-$version
docker push $repo:stack-front-latest

echo "✅ Version $version pushed for all services"
```

J'ai adapté le fichier docker-compose.yml pour le déploiement docker stack

```yml
services:
  db:
    image: clemoudo/admin2:stack-database-latest
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    image: clemoudo/admin2:stack-api-latest
    restart: always
    links:
      - "db"

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"

  front:
    image: clemoudo/admin2:stack-front-latest

  reverse:
    image: clemoudo/admin2:stack-reverse_proxy-latest
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
```

Je lance le docker stack

```text
$ docker stack deploy -c docker-compose.yml tp9
Ignoring unsupported options: links, restart

Since --detach=false was not specified, tasks will be created in the background.
In a future release, --detach=false will become the default.
Creating network tp9_default
Creating service tp9_reverse
Creating service tp9_db
Creating service tp9_api
Creating service tp9_front
```

On peut vérifier que le stack est lancé

```text
$ docker stack ls
NAME      SERVICES
tp9       4
```

On peut aussi vérifier l'exécution des différents services

```text
$ docker stack ps tp9
ID             NAME            IMAGE                                        NODE          DESIRED STATE   CURRENT STATE            ERROR     PORTS
qmhsk6v9lgij   tp9_api.1       clemoudo/admin2:stack-api-latest             vps-liam      Running         Running 26 minutes ago
4wiim60cn7as   tp9_db.1        clemoudo/admin2:stack-database-latest        vps-clement   Running         Running 26 minutes ago
tpcrabjbynpn   tp9_front.1     clemoudo/admin2:stack-front-latest           vps-arno      Running         Running 26 minutes ago
xzngynmbb5s2   tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-clement   Running         Running 26 minutes ago
```

Voila le résultat de la commande `time wget -r docker.m1-1.ephec-ti.be:8080`

```text
$ time wget -r docker.m1-1.ephec-ti.be:8080
--2025-05-05 17:17:05--  http://docker.m1-1.ephec-ti.be:8080/
Resolving docker.m1-1.ephec-ti.be (docker.m1-1.ephec-ti.be)... 54.36.182.98, 54.36.183.189, 54.36.181.67
Connecting to docker.m1-1.ephec-ti.be (docker.m1-1.ephec-ti.be)|54.36.182.98|:8080... connected.
HTTP request sent, awaiting response... 200 OK
Length: 5584 (5.5K) [text/html]
Saving to: ‘docker.m1-1.ephec-ti.be:8080/index.html’

docker.m1-1.ephec-ti.be:8080/index.htm 100%[============================================================================>]   5.45K  --.-KB/s    in 0s

2025-05-05 17:17:05 (364 MB/s) - ‘docker.m1-1.ephec-ti.be:8080/index.html’ saved [5584/5584]

Loading robots.txt; please ignore errors.
--2025-05-05 17:17:05--  http://docker.m1-1.ephec-ti.be:8080/robots.txt
Reusing existing connection to docker.m1-1.ephec-ti.be:8080.
HTTP request sent, awaiting response... 404 Not Found
2025-05-05 17:17:05 ERROR 404: Not Found.

--2025-05-05 17:17:05--  http://docker.m1-1.ephec-ti.be:8080/5mo.jpg
Reusing existing connection to docker.m1-1.ephec-ti.be:8080.
HTTP request sent, awaiting response... 200 OK
Length: 5037874 (4.8M) [image/jpeg]
Saving to: ‘docker.m1-1.ephec-ti.be:8080/5mo.jpg’

docker.m1-1.ephec-ti.be:8080/5mo.jpg   100%[============================================================================>]   4.80M   285KB/s    in 17s

2025-05-05 17:17:23 (285 KB/s) - ‘docker.m1-1.ephec-ti.be:8080/5mo.jpg’ saved [5037874/5037874]

FINISHED --2025-05-05 17:17:23--
Total wall clock time: 17s
Downloaded: 2 files, 4.8M in 17s (286 KB/s)

real    0m17.465s
user    0m0.018s
sys     0m0.055s
```

On peut voir les services lancés dans le swarm

```text
$ docker service ls
ID             NAME          MODE         REPLICAS   IMAGE                                        PORTS
2a02my5a1zod   tp9_api       replicated   1/1        clemoudo/admin2:stack-api-latest
twlw5wg0iyl0   tp9_db        replicated   1/1        clemoudo/admin2:stack-database-latest        *:3306->3306/tcp
np8se4enibyq   tp9_front     replicated   1/1        clemoudo/admin2:stack-front-latest
gbdv6npseh0n   tp9_reverse   replicated   1/1        clemoudo/admin2:stack-reverse_proxy-latest   *:8080->8080/tcp
```

On va essayer d'améliorer les perfs en augmentant le nombre de replicas

```text
$ docker service scale tp9_api=2 tp9_db=2 tp9_front=2 tp9_reverse=2
tp9_api scaled to 2
tp9_db scaled to 2
tp9_front scaled to 2
tp9_reverse scaled to 2
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service tp9_api converged
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service tp9_db converged
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service tp9_front converged
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service tp9_reverse converged
```

On peut de nouveau regarder les services

```text
$ docker service ls
ID             NAME          MODE         REPLICAS   IMAGE                                        PORTS
2a02my5a1zod   tp9_api       replicated   2/2        clemoudo/admin2:stack-api-latest
twlw5wg0iyl0   tp9_db        replicated   2/2        clemoudo/admin2:stack-database-latest        *:3306->3306/tcp
np8se4enibyq   tp9_front     replicated   2/2        clemoudo/admin2:stack-front-latest
gbdv6npseh0n   tp9_reverse   replicated   2/2        clemoudo/admin2:stack-reverse_proxy-latest   *:8080->8080/tcp
```

Le stack est bien actif

```text
$ docker stack ps tp9
ID             NAME            IMAGE                                        NODE          DESIRED STATE   CURRENT STATE            ERROR     PORTS
qmhsk6v9lgij   tp9_api.1       clemoudo/admin2:stack-api-latest             vps-liam      Running         Running 26 minutes ago
mwqwbgn833on   tp9_api.2       clemoudo/admin2:stack-api-latest             vps-arno      Running         Running 2 minutes ago
4wiim60cn7as   tp9_db.1        clemoudo/admin2:stack-database-latest        vps-clement   Running         Running 26 minutes ago
ukq0ny62dzxr   tp9_db.2        clemoudo/admin2:stack-database-latest        vps-liam      Running         Running 2 minutes ago
tpcrabjbynpn   tp9_front.1     clemoudo/admin2:stack-front-latest           vps-arno      Running         Running 26 minutes ago
rvt9pdqlnlvt   tp9_front.2     clemoudo/admin2:stack-front-latest           vps-clement   Running         Running 2 minutes ago
xzngynmbb5s2   tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-clement   Running         Running 26 minutes ago
5omwvs2v46vn   tp9_reverse.2   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Running         Running 2 minutes ago
```

L'augmentation du nombre de replicas n'a pas amélioré les perfs de manière significative.

```text
$ time wget -r docker.m1-1.ephec-ti.be:8080
--2025-05-05 19:44:22--  http://docker.m1-1.ephec-ti.be:8080/
Resolving docker.m1-1.ephec-ti.be (docker.m1-1.ephec-ti.be)... 54.36.182.98
Connecting to docker.m1-1.ephec-ti.be (docker.m1-1.ephec-ti.be)|54.36.182.98|:8080... connected.
HTTP request sent, awaiting response... 200 OK
Length: 5584 (5.5K) [text/html]
Saving to: ‘docker.m1-1.ephec-ti.be:8080/index.html’

docker.m1-1.ephec-ti.be:8080/index.htm 100%[============================================================================>]   5.45K  --.-KB/s    in 0s

2025-05-05 19:44:22 (112 MB/s) - ‘docker.m1-1.ephec-ti.be:8080/index.html’ saved [5584/5584]

Loading robots.txt; please ignore errors.
--2025-05-05 19:44:22--  http://docker.m1-1.ephec-ti.be:8080/robots.txt
Reusing existing connection to docker.m1-1.ephec-ti.be:8080.
HTTP request sent, awaiting response... 404 Not Found
2025-05-05 19:44:22 ERROR 404: Not Found.

--2025-05-05 19:44:22--  http://docker.m1-1.ephec-ti.be:8080/5mo.jpg
Reusing existing connection to docker.m1-1.ephec-ti.be:8080.
HTTP request sent, awaiting response... 200 OK
Length: 5037874 (4.8M) [image/jpeg]
Saving to: ‘docker.m1-1.ephec-ti.be:8080/5mo.jpg’

docker.m1-1.ephec-ti.be:8080/5mo.jpg   100%[============================================================================>]   4.80M   278KB/s    in 17s

2025-05-05 19:44:38 (282 KB/s) - ‘docker.m1-1.ephec-ti.be:8080/5mo.jpg’ saved [5037874/5037874]

FINISHED --2025-05-05 19:44:38--
Total wall clock time: 18s
Downloaded: 2 files, 4.8M in 17s (282 KB/s)

real    0m15.885s
user    0m0.000s
sys     0m0.068s
```

## Limitations

Pour les limitations au niveau des requêtes lourdes, on pourrait mettre en place un système de cache. Pour accélérer le téléchargement de l'image de fond, on pourrait mettre en place un système de compression des données.

## Solutions au niveau du docker swarm

### 1. Healthchecks pour l'api

Evite de router le traffic vers des conteneurs défaillants

Voici un exemple de configuration :

```yml
  api:
    image: clemoudo/admin2:stack-api-latest
    restart: always
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/misc/time"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
    depends_on:
      - db
```

### 2. Faire un Placement Constraint pour la base de données

On s'assure que les données ne bougent pas entre les noeuds et tourne sur un noeud fiable avec un stockage local persistant.

Exemple de config :

```yml
  db:
    image: clemoudo/admin2:stack-database-latest
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'
    deploy:
      placement:
        constraints:
          - node.hostname == vps-liam
```

### 3. Ajouter des limitations de ressources

Cela permet d'éviter que certains services consomment trop de mémoire et/ou de CPU.

Exemple :

```yml
deploy:
  resources:
    limits:
      cpus: '0.50'
      memory: 512M
    reservations:
      cpus: '0.25'
      memory: 256M
```

### 4. Ajouter une stratégie de redémarrage avec délai

Evite de redémarrer de manière trop précipitée et en boucle.

Exemple :

```yml
deploy:
  restart_policy:
    condition: on-failure
    delay: 5s
    max_attempts: 3
```

### 5. Ajouter un réseau `overlay`

Lorsque l'on fonctionne en Swarm, une bonne pratique est d'utiliser un réseau `overlay` explicite pour les communications inter-services.

Exemple :

```yml
networks:
  backend:
    driver: overlay

services:
  db:
    networks:
      - backend

  api:
    networks:
      - backend

  front:
    networks:
      - backend

  reverse:
    networks:
      - backend
```

## 2. Mise en place d'une cache

Voici le nouveau fichier main.py de l'api :

```python
import uuid
from datetime import datetime

from flask import Flask, request
from flask_cors import CORS
import redis  # Import Redis

import woody

app = Flask('my_api')
cors = CORS(app)

# Connexion à Redis
redis_db = redis.Redis(host='redis', port=6379, db=0, decode_responses=True)


@app.get('/api/ping')
def ping():
    return 'ping'


# ### 1. Misc service ###
@app.route('/api/misc/time', methods=['GET'])
def get_time():
    return f'misc: {datetime.now()}'


@app.route('/api/misc/heavy', methods=['GET'])
def get_heavy():
    name = request.args.get('name')
    if not name:
        return "Missing 'name' parameter", 400

    cache_key = f'heavy:{name}'
    cached = redis_db.get(cache_key)

    if cached:
        return f'cached {datetime.now()}: {cached}'

    r = woody.make_some_heavy_computation(name)
    redis_db.setex(cache_key, 60, r)  # expire after 60 seconds
    return f'computed {datetime.now()}: {r}'


# ### 2. Product Service ###
@app.route('/api/products', methods=['GET'])
def add_product():
    product = request.args.get('product')
    woody.add_product(str(product))

    # Invalidate cache
    redis_db.delete('last_product')

    return str(product) or "none"


@app.route('/api/products/<int:product_id>', methods=['GET'])
def get_product(product_id):
    return "not yet implemented"


@app.route('/api/products/last', methods=['GET'])
def get_last_product():
    cached = redis_db.get('last_product')

    if cached:
        return f'cached {datetime.now()} - {cached}'

    last_product = woody.get_last_product()  # very slow
    redis_db.setex('last_product', 30, last_product)  # cache 30s

    return f'db {datetime.now()} - {last_product}'


# ### 3. Order Service ###
@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('order')
    order_id = str(uuid.uuid4())

    process_order(order_id, product)
    return f"Your process {order_id} has been created with this product : {product}"


@app.route('/api/orders/', methods=['GET'])
def get_order():
    order_id = request.args.get('order_id')
    status = woody.get_order(order_id)
    return f'order "{order_id}": {status}'


# ### 4. Internal ###
def process_order(order_id, order):
    status = woody.make_heavy_validation(order)
    woody.save_order(order_id, status, order)


if __name__ == "__main__":
    woody.launch_server(app, host='0.0.0.0', port=5000)
```

La mise en cache des requêtes gourmandes telles que `last` et `heavy` a permis de grandement améliorer les performances.

![Capture d'écran 2025-05-07 121333](https://github.com/user-attachments/assets/30a533f5-3e68-4474-82ce-18256b3d9e1c)

## 3. CDN

Après avoir créé un compte sur _gcore_ et modifier le chemin des ressources statiques (ici juste l'image de fond). `src="http://docker.m1-1.ephec-ti.be"` -> `src="http://cdn.docker.m1-1.ephec-ti.be"`

On peut voir que l'on est passé de 18s à 2s.

![Capture d'écran 2025-05-07 132349](https://github.com/user-attachments/assets/1d3cc9d9-be12-4f8f-a176-4140ec0181e7)

![Capture d'écran 2025-05-07 131926](https://github.com/user-attachments/assets/957375b5-52b8-4ddb-b1b1-d36642e35a24)

## 4. Database

Pour améliorer les performances de la base de données plusieurs solutions sont possible : CQRS, sharding, master-slave, CouchDB (base NoSQL), caching et asynchrone.

### 4.1. CQRS (Commandd Query Responsibility Segregation)

Le CQRS consiste en la séparation des lectures et écritures, chacune est éffectuée sur un système optimisé : cache ou base NoSQL pour la lecture et base relationnelle pour l'écriture.

### 4.2. Sharding

Il consiste en la répartition des données sur plusieurs base de données. La scalabilité est horizontale.

### 4.3. Master-slave

Un base de données pour les écritures et une ou plusieurs pour les lectures. Le master va recopier son contenu dans les différents slaves.

### 4.4. Base NoSQL

Ce système de base de données n'utilise pas de schéma fixe.

### 4.5. Caching

Stocke temporairement les résultats des requêtes fréquentes.

### 4.6. Asynchrone

Le traitement est délégué à une file d’attente (queue), et le client reçoit une confirmation rapide que la demande est prise en charge.
