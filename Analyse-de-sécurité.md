# 0. Schéma réseau

![image](https://github.com/user-attachments/assets/fa79b63b-d01d-4eec-a4d3-211be3a7ec36)

# 1. Identifier les biens à protéger

- Biens physiques 
  - vps de clément
- Biens logiques
  - base de donnée mariadb
  - mailbox des différents users
  - services
    - dns
    - mail
    - web

# 2. Lister les vulnérabilités et menaces pesant sur ces biens

> Note : tous les services sont vulnérables au DDos et à l'abscence de mises à jour. C'est valable pour le vps comme pour les services conteneurisés (dns, mail, web).

## 2.1. vps

> Note : notre vps est hébergé chez OVH

Liste des différentes vulnérabilités :
1. Panne matérielle
2. Accès physique non autorisé
3. Catastrophes naturelles
4. Défaillance de l'infrastructure de réseau
5. Incidents de sécurité physiques

> ChatGPT : Ne connaissant pas bien le monde de l'hebergement, ChatGPT à rédigé cette liste. [Lien du prompt](https://chatgpt.com/share/6801441b-281c-8012-8859-e461d682b4a1)

## 2.2. Base de données

1. Exposition du port mariadb
2. Mauvaise isolation inter-conteneur
3. Identifiants stockés en clair
4. Volumes non sécurisés
5. Utilisation du compte root

> Note : Nous utilisons une instance de mariadb conteneurisée

## 2.3. Mailbox 

1. Volumes non sécurisés
2. Open relay
3. Comptes mail mal sécurisés

## 2.4. Service mail

1. Absence de chiffrement
2. Mauvaise configuration des protocoles SPF, DKIM ou DMARC
3. Abscence d'anti-spam (SpamAssassin)

## 2.5. Services dns

1. Injection d'informations falsifiées
2. Tunnelling
3. Abscence de DNSSEC
4. Fuite d'informations par transfert de zone

## 2.6. Services web

1. Mauvais contrôle d’accès
2. Failles cryptographiques
3. Mauvaises configurations de sécurité
4. Surveillance insuffisante

> Note : reprise des menaces du cours théorique.
