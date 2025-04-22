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

# Amélioration des performances
## API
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

## Reverse proxy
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
