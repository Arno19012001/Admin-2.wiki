# TP10 : High Scalability on Woodytoys

Noms des auteurs :  Clément Vier, Liam Gérard, Arno Stärkel
Date de réalisation : 14/05/2025

## 1. Micro-services

Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.

Nous avons décidé de diviser notre api par catégories: misc, product et order.

![woody_microservices](https://github.com/user-attachments/assets/e82cf99b-b03f-4e68-bc95-a88f0e6b4b82)

- Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?

Nous avons créé des fichier python contenant seulement les routes associées à sa catégorie. Ensuiste, depuis la même image, on peut lancer plusieurs conteneurs mais qui lance une commande différente (python misc.py ou python order.py).

- Qu'avez-vous changé dans votre configuration nginx?

Nous avons fait un bloc location par micro service pour bien diriger les requêtes.

## 2. Communication Asynchrone

Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  N'hésitez pas à illustrer vos explications par un schéma.

Nous avons mis en place une messagerie pour la route /api/orders/do qui s'occupe du passage des commandes. Le micro service pour les orders s'occupe d'émettre les messages qui contiennent l'id de la commande et le produit commandé. Un service order_worker va recevoir les messages et va s'occuper de faire la heavy_validation.

![woody_rabbit](https://github.com/user-attachments/assets/c0d7c0f4-d402-4e02-9292-ae0d5c101d64)

Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure.

Nous avons modifié le fichier order.py pour qu'il émette les messages à RabbitMQ et ajouté order_worker.py qui va lire les messages et effectuer la fonction make_heavy_validation.

## 3. API Gateway

- Documentez comment vous avez protégé votre API contre une utilisation abusive.

Nous avons ajouté cette ligne dans le bloc http de notre config nginx `limit_req_zone $binary_remote_addr zone=api_limit:10m rate=60r/m;`
- $binary_remote_addr: Utilise l'adresse IP du client comme clé de suivi. La version binaire est plus compacte.
- zone=api_limit:10m: Crée une zone de mémoire partagée nommée api_limit d'une taille de 10 mégaoctets. Cette zone stocke l'état des requêtes pour chaque clé (IP). 1 Mo peut stocker environ 16 000 états. 10 Mo est généralement suffisant pour commencer.
- rate=60r/m: Définit le taux maximum à 60 requêtes par minute pour une même adresse IP. Vous pouvez aussi utiliser r/s pour requêtes par seconde (par exemple, 1r/s).

Puis nous avons ajouté `limit_req zone=api_limit burst=10 nodelay;` dans chaque bloc location
- zone=api_limit: Spécifie quelle zone de limitation de débit utiliser (celle définie précédemment).
- burst=10: Permet à un client de dépasser le taux défini par un maximum de 10 requêtes. Ces requêtes "en rafale" seront traitées. Au-delà, les requêtes seront rejetées (avec nodelay) ou mises en file d'attente (sans nodelay). Cela aide à gérer les pics de trafic légitimes sans pénaliser immédiatement l'utilisateur.
- nodelay: Si une requête arrive alors que le client a dépassé son quota (taux + burst), Nginx la rejette immédiatement avec un code HTTP 503 (Service Temporarily Unavailable) par défaut. Sans nodelay, Nginx mettrait en file d'attente les requêtes excédentaires pour les traiter au taux autorisé, ce qui peut ne pas être souhaitable pour une API gateway où une réponse rapide (même d'erreur) est préférée.

- Expliquez votre procédure de validation de votre API Gateway.

Lorsque l'on effectue un grand nombre de requête, à partir d'un moment nos requêtes sont bloquées par le reverse proxy.

![image](https://github.com/user-attachments/assets/63cf424d-943c-43b2-9abc-2cb2c94a0492)

![image](https://github.com/user-attachments/assets/72417f9b-a3b4-48f8-ac5f-9f8d972a4a47)

