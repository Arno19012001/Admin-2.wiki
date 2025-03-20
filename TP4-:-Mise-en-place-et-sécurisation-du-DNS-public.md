Noms des auteurs :  Arno Stärkel, Clément Vier, Liam Gerard
Date de réalisation : 6/03/2025

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

m1-1.ephec-ti.be

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container
Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions. 

Le serveur est en mode résolveur pour l'instant et il écoute sur tous les ports 
 
### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 

1) l'interdiction de la récursion et de la mise en cache grâce à ```recursion no``` et ```allow-query-cache {none;}```
2) requête acceptée depuis tout internet grâce à ```allow-query {any;}```
3) définition du serveur en tant que maître de la zone en lui indiquant le fichier de zone à utiliser : 

```
zone "m1-1.ephec-ti.be." {
  type master;
  file "/etc/bind/m1-1.zone";
  allow-transfer {
    none;
  };
};
```

- Pourquoi interdit-on la récursion ? 

Parce que on a pas besoin de la résolution des noms de domaine. Une récursion est utilisée dans la résolution.

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  

Non, parce qu'on fait du DNS public et il y a donc aucun intérêt à avoir une résolution inverse.

Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.

 ```
 options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

 zone "m1-1.ephec-ti.be." {
  type master;
  file "/etc/bind/m1-1.zone";
  allow-transfer {
    none;
  };
};
```
```
$ORIGIN m1-1.ephec-ti.be.
$TTL 86400

@       IN      SOA     ns.m1-1.ephec-ti.be.    hostmaster.ns.m1-1.ephec-ti.be. (
                        2025030602   ; Numéro de série (format YYYYMMDDNN)
                        3600         ; Rafraîchissement (1 heure)
                        1800         ; Requête de mise à jour (30 minutes)
                        1209600      ; Expiration (2 semaines)
                        86400  )     ; Minimum TTL (1 jour)


        IN      NS      ns.m1-1.ephec-ti.be.


ns      IN      A       54.36.181.67
www     IN      CNAME   ns
```
 

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées?

```docker build -t mon_dns .```
```docker run -d --name=dns -p53:53/tcp -p53:53/udp mon_dns```
```docker exec -ti dns bash```
```docker restart dns```
 
- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

```
clement@vps-23779fd6:~/tp4_dns$ dig @localhost www.m1-1.ephec-ti.be

; <<>> DiG 9.18.33-1~deb12u2-Debian <<>> @localhost www.m1-1.ephec-ti.be
; (2 servers found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 60607
;; flags: qr aa rd; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 401ef6fa3c3db3750100000067c9a104def237238df6a206 (good)
;; QUESTION SECTION:
;www.m1-1.ephec-ti.be.          IN      A

;; ANSWER SECTION:
www.m1-1.ephec-ti.be.   86400   IN      CNAME   ns.m1-1.ephec-ti.be.
ns.m1-1.ephec-ti.be.    86400   IN      A       54.36.181.67

;; Query time: 0 msec
;; SERVER: ::1#53(localhost) (UDP)
;; WHEN: Thu Mar 06 13:20:04 UTC 2025
;; MSG SIZE  rcvd: 110
```
On peut voir que cela fonctionne.

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

On a les logs de bind en allant dans ce fichier : ```/var/log/bind/default.log``` amis pas du container.


## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile.

```
FROM internetsystemsconsortium/bind9:9.18       // image de base
RUN apk update && apk add bash && apk add nano  // mise à jour et installation de bash et nano
COPY named.conf /etc/bind/named.conf            // copie du fichier de config
COPY m1-1.zone /etc/bind/m1-1.zone              // copie du fichier de zone
```
 
- Comment avez-vous validé votre image ?

En testant le bon fonctionnement du container.
 
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

```
m1-1    IN    NS    ns.m1-1.ephec-ti.be. 
ns.m1-1 IN    A     54.36.181.67
```

- Montrez via des screenshots que la délégation fonctionne.

![image](https://github.com/user-attachments/assets/ab5ec2a4-d218-43ef-8e64-317a6403bbfe)
![image](https://github.com/user-attachments/assets/084c66e9-f472-4fb6-8a38-85b2653d0676)

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster

![image](https://github.com/user-attachments/assets/c1fc660f-8c37-4a4b-8d54-0231ef6a7f62)

- Expliquez avec vos mots ce que signifie chaque test

Système : Vérifie si les serveurs DNS sont accessibles et fonctionnent correctement.

Basique : Vérifie la validité du domaine et des réponses DNS de base.

Adresse : Analyse les adresses IP associées aux serveurs DNS (IPv4/IPv6).

Connectivité : Vérifie si les serveurs DNS sont joignables et s’ils sont répartis sur plusieurs réseaux.

Cohérence : Vérifie que tous les serveurs DNS renvoient les mêmes informations.

DNSSEC : Teste la présence et la validité de la signature DNSSEC (sécurisation du DNS).

Délégation : Vérifie que le domaine a au moins deux serveurs DNS valides (actuellement, un seul est configuré).

Serveur de nom : Analyse le bon fonctionnement des serveurs DNS (temps de réponse, format des réponses, etc.).

Syntaxe : Vérifie que les enregistrements DNS sont bien formattés et conformes aux standards.

Zone : Vérifie la configuration globale de la zone DNS (SOA, TTL, enregistrements, etc.).

- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

La zone fonctionne globalement bien mais possède quand même quelques points à régler pour un fonctionnement optimal. 

Erreur en délégation : Notre zone ne respecte pas le principe de redondance car elle ne possède qu'un seul serveur DNS. \
Solution : Ajouter un deuxième serveur DNS.

Avertissement en connectivité : Notre serveur DNS est dans un seul AS et un seul préfixe IP, ce qui réduit la résilience. \
Solution : Héberger un second serveur DNS sur un autre réseau (autre fournisseur ou autre AS).

Problème d'IPv6 : Aucune adresse IPv6 n'est détectée. \
Solution : Configurer un Ressource Record de type AAAA.

Absence de DNSSEC : Il n'y a pas enregistrements de type "DS", ni de type "DNSKEY" pour la zone. La zone n'est pas signée avec DNSSEC. \
Solution : Ajouter un service DNSSEC. Vérifier si la signature DNSSEC est bien activée et correctement configurée.

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 

# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 

![image](https://github.com/user-attachments/assets/b1a04cb2-0a9d-4579-b4f2-4e7f25b6d660)

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS

`dnssec-dsfromkey Km1-1.ephec-ti.be.+013+45465.key`

- Reproduisez ici votre record DS. 

`m1-1.ephec-ti.be. IN DS 45465 13 2 3C80B0B45301181692C6939CCE6DC1AE3E3E3E5CC101B776BB33BE4BFCA3D27B`

## 2.3. Tester la sécurisation d'une zone DNS

- Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 

![image](https://github.com/user-attachments/assets/852b6d00-d379-4d50-ad3b-785c35a5f7ea)

![image](https://github.com/user-attachments/assets/794abc3b-6223-47e3-b8ae-6b076886f0ed)

![image](https://github.com/user-attachments/assets/c97aa694-6877-4754-be3e-41808317b2e5)

![image](https://github.com/user-attachments/assets/931c84a3-ad50-448b-a8b0-ef485b1bdafe)

En résumé, la configuration du DNSSEC est correcte mais l'absence de Record DS dans la zone parente empêche de valider les RR.

## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

C'est l'instruction `dnssec-validation yes;` dans les options de la zone du fichier `named.conf` qui permet de controler si un résolveur effectue une validation DNSSEC.

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  




