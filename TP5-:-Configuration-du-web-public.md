# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

VPS de Clément pour le service DNS et web.

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

Fichier de config : `/etc/nginx/nginx.conf`
Fichiers html : `/var/www/html/www`

# 1. Configuration de base d'un serveur web

- Pour lancer le container dns : `docker run -d --name=dns -p53:53/tcp -53:53/udp mon_dns`
- Pour lancer le container web : `docker run -d --name=web -p80:80 -v $(pwd)/www:/var/www/html/www mon_web`

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site

Voir fichier 

- le Virtual Hosting

**Attention** : lors de la modification du fichier de zone `m1-1.zone` du serveur dns, il ne faut pas oublier de changer la date de modification.

- la configuration des logs. 

Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  