# TP3 : Sécurisation des VPS

Noms des auteurs :  Arno Stärkel, Clément Vier, Liam Gerard

Date de réalisation : 20/02/2025

## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation  ==> ```sudo apt update && sudo apt upgrade```
- [ ] Modifier le port d'écoute SSH par défaut.  ==> ```sudo nano /etc/ssh/sshd_config```  ==> je modifie le port(ici 22, pour éviter de prendre un port 
     déja utilisé, je choisis entre 49152 et 65535).  ==> reboot du service: ```sudo systemctl restart sshd```
- [ ] Créer un utilisateur avec des droits restreints ==> ```sudo adduser nouveau```
- [ ] Désactiver l'accès SSH de l'utilisateur ```root``` ==>  ```sudo nano /etc/ssh/sshd_config``` ==> modifier ```PermitRootLogin no```
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)  ==>  ```sudo apt install ufw``` afin d'installer 'ufw' ==> ```sudo ufw allow 'numéro de port'``` pour autoriser les connections sur ce port ==> ```sudo ufw enable``` afin d'activer le pare-feu ==> on peut utiliser ```sudo ufw status``` pour vérifier que les ports soient bien ouverts.
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre). Copié collé de la config présente sur OVH dans les règles JAIL pour le service SSH.

==> conffig a coller, attention à certains éléments présents 2 fois
```
[sshd]
enabled = true
port = ssh
filter = sshd
maxretry = 3
findtime = 5m
bantime  = 30m
```


Il faut ensuite créer un fichier pour stocker les logs  ==> `sudo touch /var/log/auth.log`.  
Ensuite il faut redémarrer le système fail2ban ==> `sudo systemctl restartfail2ban.service`. 


## 2. Mise en place de l'authentification SSH par clé

Pour mettre cela en place, nous avons commencé par générer une clé ssh, a l'aide de la commande `ssh-keygen`  

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 
