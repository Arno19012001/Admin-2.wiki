# Commandes utiles : 

```
docker stack deploy -c docker-compose.yml <votre_stack>
```

### Expliquez pourquoi l’utilisation de la directive ```build``` ne convient pas dans le contexte Docker Swarm ?

L’utilisation de la directive ```build``` dans un fichier ```docker-compose.yml``` n’est pas adaptée au contexte de Docker Swarm, car Swarm ne construit pas les images, il les déploie. Lorsqu’on utilise ```docker stack deploy``` pour déployer une application avec Swarm, toutes les images doivent déjà être disponibles (localement ou sur un registre Docker), car cette commande ne prend pas en charge la directive ```build```.

Par conséquent, la bonne pratique consiste à d’abord construire l’image Docker localement (ou via une pipeline CI/CD), puis à la pousser vers un registre Docker. Ensuite, dans le fichier ```docker-compose.yml```, on doit utiliser la directive ```image ```pour référencer cette image, afin que tous les nœuds du cluster puissent y accéder et la déployer correctement.

## Découverte du service Web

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

## Amélioration des performances
### API
Modification de main.py pour l'api : 
- Cache pour /api/products/last et /api/misc/heavy
- Traitement asynchrone pour /api/orders/do via threading.Thread
```
import uuid
import threading
from datetime import datetime

from flask import Flask, request
from flask_cors import CORS
import redis
import woody

app = Flask('my_api')
cors = CORS(app)

# Connexion Redis
redis_db = redis.Redis(host='redis', port=6379, db=0, decode_responses=True)

# ### Ping
@app.get('/api/ping')
def ping():
    return 'ping'


# ### 1. Misc service (divers)
@app.route('/api/misc/time', methods=['GET'])
def get_time():
    return f'misc: {datetime.now()}'

@app.route('/api/misc/heavy', methods=['GET'])
def get_heavy():
    name = request.args.get('name', '')
    cache_key = f"heavy:{name}"
    cached_value = redis_db.get(cache_key)

    if cached_value:
        return f'{datetime.now()}: {cached_value} (cached)'

    result = woody.make_some_heavy_computation(name)
    redis_db.setex(cache_key, 60, result)  # expire dans 60 secondes

    return f'{datetime.now()}: {result}'


# ### 2. Product Service
@app.route('/api/products', methods=['GET'])
def add_product():
    product = request.args.get('product')
    if not product:
        return "No product provided", 400

    woody.add_product(str(product))
    redis_db.delete("products:last")  # invalider le cache
    return str(product)

@app.route('/api/products/<int:product_id>', methods=['GET'])
def get_product(product_id):
    return "not yet implemented"

@app.route('/api/products/last', methods=['GET'])
def get_last_product():
    cache_key = "products:last"
    cached_value = redis_db.get(cache_key)

    if cached_value:
        return f'db: {datetime.now()} - {cached_value} (cached)'

    last_product = woody.get_last_product()
    redis_db.setex(cache_key, 60, last_product)  # expire dans 60 secondes

    return f'db: {datetime.now()} - {last_product}'


# ### 3. Order Service
@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('order')
    if not product:
        return "No order provided", 400

    order_id = str(uuid.uuid4())

    # traitement asynchrone
    threading.Thread(target=process_order, args=(order_id, product)).start()

    return f"Your process {order_id} has been created with this product : {product}"

@app.route('/api/orders/', methods=['GET'])
def get_order():
    order_id = request.args.get('order_id')
    status = woody.get_order(order_id)

    return f'order \"{order_id}\": {status}'


# #### 4. Internal service
def process_order(order_id, order):
    status = woody.make_heavy_validation(order)
    woody.save_order(order_id, status, order)


if __name__ == "__main__":
    woody.launch_server(app, host='0.0.0.0', port=5000)
```

Il faut aussi ajouter un conteneur redis au docker-compose.yml
```
redis:
    image: redis:alpine
    ports:
      - "6379:6379"
```

### Reverse proxy
Modification pour le proxy : 
- Gzip (compression)
- Keep-alive (connexion persistante)
- Cache côté reverse proxy
```
server {
  listen 8080;

  # ---- BACKEND API ----
  location /api {
    proxy_pass http://api:5000;

    # Optimisations réseau
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;

    # Compression
    gzip on;
    gzip_types application/json text/plain text/css application/javascript;

    # Cache pour les endpoints "lents"
    proxy_cache my_cache;
    proxy_cache_valid 200 10s;
    proxy_cache_key $scheme$proxy_host$uri$is_args$args;
  }

  # ---- FRONT-END ----
  location / {
    proxy_pass http://front:80;

    # Simulation de charge : ne pas modifier
    limit_rate 300k;
  }
}

# Cache config globale
proxy_cache_path /tmp/nginx_cache levels=1:2 keys_zone=my_cache:10m inactive=60s use_temp_path=off;
```

## Résultat

On voit bien ici que les requêtes lourdes sont mise en cache car si l'a réponse est inchangée, on a un énorme gain de performance.

![image](https://github.com/user-attachments/assets/6d5ca91b-7f82-4188-a82b-742396c2a086)

![image](https://github.com/user-attachments/assets/e0d98976-26b5-4485-ac20-f38f6cced34f)

## Déploiement sur Swarm

Fichier build_push.sh
```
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
```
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
```
$ docker stack deploy -c docker-compose.yml tp9
Ignoring unsupported options: links, restart

Since --detach=false was not specified, tasks will be created in the background.
In a future release, --detach=false will become the default.
Creating network tp9_default
Creating service tp9_reverse
Creating service tp9_db
Creating service tp9_api
Creating service tp9_redis
Creating service tp9_front
```

On peut vérifier que le stack est lancé
```
$ docker stack ls
NAME      SERVICES
tp9       5
```

On peut aussi vérifier l'exécution des différents services
```
$ docker stack ps tp9
ID             NAME                IMAGE                                        NODE          DESIRED STATE   CURRENT STATE                     ERROR                       PORTS
vzbf1hg569tz   tp9_api.1           clemoudo/admin2:stack-api-latest             vps-arno      Running         Running 4 seconds ago                         
uzeq57xx6qsz   tp9_db.1            clemoudo/admin2:stack-database-latest        vps-clement   Running         Running about a minute ago                    
7mm0sldbs7og   tp9_front.1         clemoudo/admin2:stack-front-latest           vps-liam      Running         Running 59 seconds ago                        
fiqj90cbpqa5   tp9_redis.1         redis:alpine                                 vps-clement   Running         Running about a minute ago                    
w9jfn50n60r7   tp9_reverse.1       clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Running         Starting less than a second ago               
203xcsngb7a4    \_ tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Shutdown        Failed 5 seconds ago              "task: non-zero exit (1)"
lp14751z3745    \_ tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Shutdown        Failed 12 seconds ago             "task: non-zero exit (1)"
tdedofmicwbh    \_ tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Shutdown        Failed 19 seconds ago             "task: non-zero exit (1)"
4yhl9hxa4ybh    \_ tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Shutdown        Failed 26 seconds ago             "task: non-zero exit (1)"
```

Voila le résultat de la commande `time wget -r www.m1-1.ephec-ti.be`
```
$ time wget -r www.m1-1.ephec-ti.be
--2025-04-23 10:09:29--  http://www.m1-1.ephec-ti.be/
Resolving www.m1-1.ephec-ti.be (www.m1-1.ephec-ti.be)... 54.36.181.67
Connecting to www.m1-1.ephec-ti.be (www.m1-1.ephec-ti.be)|54.36.181.67|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 5584 (5.5K) [text/html]
Saving to: ‘www.m1-1.ephec-ti.be/index.html’

www.m1-1.ephec-ti.be/index.html        100%[============================================================================>]   5.45K  --.-KB/s    in 0s

2025-04-23 10:09:29 (287 MB/s) - ‘www.m1-1.ephec-ti.be/index.html’ saved [5584/5584]

Loading robots.txt; please ignore errors.
--2025-04-23 10:09:29--  http://www.m1-1.ephec-ti.be/robots.txt
Reusing existing connection to www.m1-1.ephec-ti.be:80.
HTTP request sent, awaiting response... 404 Not Found
2025-04-23 10:09:29 ERROR 404: Not Found.

--2025-04-23 10:09:29--  http://www.m1-1.ephec-ti.be/5mo.jpg
Reusing existing connection to www.m1-1.ephec-ti.be:80.
HTTP request sent, awaiting response... 200 OK
Length: 5037874 (4.8M) [image/jpeg]
Saving to: ‘www.m1-1.ephec-ti.be/5mo.jpg’

www.m1-1.ephec-ti.be/5mo.jpg           100%[============================================================================>]   4.80M   107KB/s    in 27s

2025-04-23 10:09:55 (184 KB/s) - ‘www.m1-1.ephec-ti.be/5mo.jpg’ saved [5037874/5037874]

FINISHED --2025-04-23 10:09:55--
Total wall clock time: 27s
Downloaded: 2 files, 4.8M in 27s (184 KB/s)

real    0m26.269s
user    0m0.044s
sys     0m0.274s
```

On peut voir les services lancés dans le swarm
```
$ docker service ls
ID             NAME          MODE         REPLICAS   IMAGE                                        PORTS
kkqy0pzweyyq   tp9_api       replicated   1/1        clemoudo/admin2:stack-api-latest
41vids263y2m   tp9_db        replicated   1/1        clemoudo/admin2:stack-database-latest        *:3306->3306/tcp
oze5pocsvb1o   tp9_front     replicated   1/1        clemoudo/admin2:stack-front-latest
ka641tsljyge   tp9_redis     replicated   1/1        redis:alpine                                 *:6379->6379/tcp
taoe0u98554n   tp9_reverse   replicated   1/1        clemoudo/admin2:stack-reverse_proxy-latest   *:80->8080/tcp
```

On va essayer d'améliorer les perfs en augmentant le nombre de replicas
```
$ docker service scale tp9_api=2 tp9_db=2 tp9_front=2 tp9_redis=2 tp9_reverse=2
tp9_api scaled to 2
tp9_db scaled to 2
tp9_front scaled to 2
tp9_redis scaled to 2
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
verify: Service tp9_redis converged
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service tp9_reverse converged
```

On peut de nouveau regarder les services
```
$ docker service ls
ID             NAME          MODE         REPLICAS   IMAGE                                        PORTS
kkqy0pzweyyq   tp9_api       replicated   2/2        clemoudo/admin2:stack-api-latest
41vids263y2m   tp9_db        replicated   2/2        clemoudo/admin2:stack-database-latest        *:3306->3306/tcp
oze5pocsvb1o   tp9_front     replicated   2/2        clemoudo/admin2:stack-front-latest
ka641tsljyge   tp9_redis     replicated   2/2        redis:alpine                                 *:6379->6379/tcp
taoe0u98554n   tp9_reverse   replicated   2/2        clemoudo/admin2:stack-reverse_proxy-latest   *:80->8080/tcp
```

Le stack est bien actif
```
$ docker stack ps tp9
ID             NAME                IMAGE                                        NODE          DESIRED STATE   CURRENT STATE            ERROR                       PORTS
vzbf1hg569tz   tp9_api.1           clemoudo/admin2:stack-api-latest             vps-arno      Running         Running 45 minutes ago                        
8jsspnwr0juf   tp9_api.2           clemoudo/admin2:stack-api-latest             vps-liam      Running         Running 3 minutes ago                         
uzeq57xx6qsz   tp9_db.1            clemoudo/admin2:stack-database-latest        vps-clement   Running         Running 46 minutes ago                        
jj751hf2go2y   tp9_db.2            clemoudo/admin2:stack-database-latest        vps-arno      Running         Running 4 minutes ago                         
7mm0sldbs7og   tp9_front.1         clemoudo/admin2:stack-front-latest           vps-liam      Running         Running 46 minutes ago                        
gfc5dt3amf33   tp9_front.2         clemoudo/admin2:stack-front-latest           vps-clement   Running         Running 4 minutes ago                         
fiqj90cbpqa5   tp9_redis.1         redis:alpine                                 vps-clement   Running         Running 46 minutes ago                        
liy4onqyqj0z   tp9_redis.2         redis:alpine                                 vps-liam      Running         Running 4 minutes ago                         
w9jfn50n60r7   tp9_reverse.1       clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Running         Running 45 minutes ago                        
203xcsngb7a4    \_ tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Shutdown        Failed 45 minutes ago    "task: non-zero exit (1)"
lp14751z3745    \_ tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Shutdown        Failed 46 minutes ago    "task: non-zero exit (1)"
tdedofmicwbh    \_ tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Shutdown        Failed 46 minutes ago    "task: non-zero exit (1)"
4yhl9hxa4ybh    \_ tp9_reverse.1   clemoudo/admin2:stack-reverse_proxy-latest   vps-arno      Shutdown        Failed 46 minutes ago    "task: non-zero exit (1)"
rkaabyvm9xse   tp9_reverse.2       clemoudo/admin2:stack-reverse_proxy-latest   vps-liam      Running         Running 4 minutes ago
```

L'augmentation du nombre de replicas n'a pas amélioré les perf
```
$ time wget -r www.m1-1.ephec-ti.be
--2025-04-23 10:45:43--  http://www.m1-1.ephec-ti.be/
Resolving www.m1-1.ephec-ti.be (www.m1-1.ephec-ti.be)... 54.36.181.67
Connecting to www.m1-1.ephec-ti.be (www.m1-1.ephec-ti.be)|54.36.181.67|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 5584 (5.5K) [text/html]
Saving to: ‘www.m1-1.ephec-ti.be/index.html’

www.m1-1.ephec-ti.be/index.html        100%[============================================================================>]   5.45K  --.-KB/s    in 0s

2025-04-23 10:45:43 (194 MB/s) - ‘www.m1-1.ephec-ti.be/index.html’ saved [5584/5584]

Loading robots.txt; please ignore errors.
--2025-04-23 10:45:43--  http://www.m1-1.ephec-ti.be/robots.txt
Reusing existing connection to www.m1-1.ephec-ti.be:80.
HTTP request sent, awaiting response... 404 Not Found
2025-04-23 10:45:43 ERROR 404: Not Found.

--2025-04-23 10:45:43--  http://www.m1-1.ephec-ti.be/5mo.jpg
Reusing existing connection to www.m1-1.ephec-ti.be:80.
HTTP request sent, awaiting response... 200 OK
Length: 5037874 (4.8M) [image/jpeg]
Saving to: ‘www.m1-1.ephec-ti.be/5mo.jpg’

www.m1-1.ephec-ti.be/5mo.jpg           100%[============================================================================>]   4.80M   300KB/s    in 17s

2025-04-23 10:45:59 (297 KB/s) - ‘www.m1-1.ephec-ti.be/5mo.jpg’ saved [5037874/5037874]

FINISHED --2025-04-23 10:45:59--
Total wall clock time: 17s
Downloaded: 2 files, 4.8M in 17s (297 KB/s)

real    0m16.166s
user    0m0.058s
sys     0m0.193s
```

