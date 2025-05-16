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

### Vulnérabilités physiques

1. Panne matérielle : défaillance d'un composant pouvant mener à une interruption du service
2. Accès physique non autorisé : intrusion dans la salle serveur par une personne non habilitée.
3. Catastrophes naturelles : inondations, tremblement de terre,... qui peuvent endommager le matériel. 
4. Défaillance de l'infrastructure de réseau : panne d'un ou plusieurs équipements réseau entrainant une perte de connection.
5. Incidents de sécurité physiques : vandalisme, cambriolage,...
6. Mots de passe faibles : c'est un risque si ils peuvent être brut forcé facilement.
7. Services exposés : des services accessibles depuis internet et mal sécurisés représentent un risque.

> ChatGPT : Ne connaissant pas bien le monde de l'hebergement, ChatGPT à rédigé cette liste. [Lien du prompt](https://chatgpt.com/share/6801441b-281c-8012-8859-e461d682b4a1)


### Vulnérabilités réseau du VPS

1. Accès SSH exposé à Internet : bien que le port ait été déplacé, il reste accessible publiquement et vulnérable à des attaques par force brute.
2. Absence de bastion/jump host : l’accès se fait directement au VPS sans passer par une passerelle sécurisée.
3. Aucune authentification forte : l’accès SSH ne dispose pas de second facteur (2FA).
4. Services exposés sans restriction IP : HTTP, Mail, etc. sont accessibles depuis l’extérieur.

## 2.2. Base de données

1. Exposition du port mariadb :  DB accessible depuis l'extérieur donc vulnérable.
2. Mauvaise isolation inter-conteneur : un conteneur peut accéder aux données d'un autre conteneur.
3. Identifiants stockés en clair : mots de passe visibles dans les fichiers/codes.
4. Volumes non sécurisés : données non chiffrées ou accessible sans restriction.
5. Utilisation du compte root : tous les privilèges, risque si le compte est compromis.

> Note : Nous utilisons une instance de mariadb conteneurisée

## 2.3. Mailbox 

1. Volumes non sécurisés : boîtes mail stockées sans chiffrement.
2. Open relay : serveur mail qui permet l’envoi de mails sans contrôle.
3. Comptes mail mal sécurisés : mots de passe faibles ou absence d’authentification forte.

## 2.4. Service mail

1. Absence de chiffrement : les mails peuvent être interceptés en clair.
2. Mauvaise configuration des protocoles SPF, DKIM ou DMARC : risque de spoofing (usurpation d'une adresse email)
3. Abscence d'anti-spam (SpamAssassin) : spams non filtrés, risque de fishing.

## 2.5. Services dns

1. Injection d'informations falsifiées : cache poisonning.
2. Tunnelling : utilisation du DNS pour contourner le pare-feu.
3. Abscence de DNSSEC : aucune vérification de l'authenticité des réponse DNS.
4. Fuite d'informations par transfert de zone : un attaquant peut obtenir la liste des domaines internes.

## 2.6. Services web

1. Mauvais contrôle d’accès : des utilisateurs ont accès à des ressources non autorisées.
2. Failles cryptographiques : utilisations d'algorithmes mal implantés.  
3. Mauvaises configurations de sécurité : options serveurs non sécurisées.
4. Surveillance insuffisante : pas de logs ou d'alertes.

> Note : reprise des menaces du cours théorique.

# 3. Evaluer les risques
## 3.0. Général

1. DDoS : risque de dénis de services. La probabilité est faible étant donné la taille de notre infrastructure (3 services).

2. Logiciel non-mis à jour : risque de failles logicielles non-corrigées et d'intrusion dans le système. La probabilité est élevée car les versions des logiciels utilisés pour nos services ne sont pas forcément les plus récentes. En effet, même les publieurs d'images vérifiées n'utilisent pas toujours les dernières versions.

## 3.1. vps

1. **Panne matérielle**
   - Risque : indisponibilité prolongée du VPS, perte de données si les sauvegardes sont absentes ou incomplètes.
   - Probabilité : moyenne. OVH dispose de redondances, mais aucune infrastructure n’est exempte de défaillances matérielles ponctuelles.

2. **Accès physique non autorisé**
   - Risque : compromission des données stockées sur le serveur (accès, copie ou altération), introduction de matériel malveillant.
   - Probabilité : faible. Les centres de données d’OVH sont sécurisés (surveillance, contrôle d’accès), mais une compromission physique ciblée reste théoriquement possible.

3. **Catastrophes naturelles**
   - Risque : perte totale ou partielle du matériel, interruption de service prolongée, voire perte de données.
   - Probabilité : très faible. Les centres de données sont généralement conçus pour résister à ces aléas, mais le risque n’est jamais nul.

4. **Défaillance de l’infrastructure de réseau**
   - Risque : perte de connectivité du VPS, indisponibilité des services DNS, mail, web, etc.
   - Probabilité : moyenne à élevée. Bien que rare, une panne réseau d’un opérateur majeur comme OVH peut survenir (ex. erreurs BGP, incidents de fibre).

5. **Incidents de sécurité physique**
   - Risque : interruption de services, perte de matériel, compromission de données si les dispositifs de stockage sont accessibles.
   - Probabilité : faible. OVH possède un haut niveau de sécurité physique, mais des cas rares peuvent se produire, comme l’incendie de Strasbourg en 2021.

> ChatGPT : même raison que pour le point [2.1.](#21-vps) [Lien du prompt](https://chatgpt.com/share/6801f3b0-9528-8012-a159-6dab5970fb7a)

## 3.2. Base de données

1. **Exposition du port MariaDB**  
   - Risque : accès non autorisé à la base de données.  
   - Probabilité : Moyenne. Par défaut, Docker peut exposer les ports si la configuration n'est pas stricte.

2. **Mauvaise isolation inter-conteneurs**  
   - Risque : si un conteneur est compromis (ex : PHP), il peut accéder au conteneur MariaDB.  
   - Probabilité : Élevée. Les conteneurs partagent souvent le même réseau bridge par défaut.

3. **Identifiants stockés en clair**  
   - Risque : compromission des identifiants si un attaquant accède au conteneur ou à l’hôte.  
   - Probabilité : Moyenne à élevée. Pratique courante si les variables d’environnement ou fichiers ne sont pas protégés.

4. **Volumes non sécurisés**  
   - Risque : accès non restreint aux fichiers de données persistants.  
   - Probabilité : Moyenne. Mauvaise gestion des permissions ou montages non isolés.

5. **Utilisation du compte root**  
   - Risque : si les identifiants sont compromis, l’attaquant a un accès total à la base.  
   - Probabilité : Moyenne à élevée. Le compte root est souvent utilisé par défaut.

## 3.3. Mailbox

1. **Volumes non sécurisés**  
   - Risque : accès ou modification directe des courriels stockés.  
   - Probabilité : Moyenne. Voir point précédent (3.2.4).

2. **Open relay**  
   - Risque : le serveur peut être utilisé pour envoyer du spam.  
   - Probabilité : Faible à moyenne. Risque dépendant de la configuration du serveur SMTP.

3. **Comptes mail mal sécurisés**  
   - Risque : accès abusif à des comptes par force brute ou devinette.  
   - Probabilité : Élevée. Les mots de passe faibles ou réutilisés sont fréquents.

## 3.4. Service mail

1. **Absence de chiffrement (STARTTLS)**  
   - Risque : interception des identifiants ou du contenu des messages.  
   - Probabilité : Moyenne. Négligé si pas activé explicitement dans la configuration des serveurs.

2. **Mauvaise configuration de SPF, DKIM, DMARC**  
   - Risque : spoofing, les mails du domaine peuvent être considérés comme du spam.  
   - Probabilité : Élevée. Les erreurs de configuration sont fréquentes dans les petites infrastructures.

3. **Absence d’anti-spam (ex. SpamAssassin)**  
   - Risque : réception de spam massive dans les boîtes.  
   - Probabilité : Moyenne. Ce n’est pas toujours priorisé lors du déploiement initial.

## 3.5. Services DNS

1. **Injection d'informations falsifiées (cache poisoning, ID spoofing)**  
   - Risque : redirection vers de fausses adresses.  
   - Probabilité : Moyenne. Dépend du serveur DNS utilisé et de ses protections natives.

2. **DNS tunneling**  
   - Risque : exfiltration de données ou contournement de firewall.  
   - Probabilité : Faible à moyenne. Possible si le serveur DNS accepte tout trafic sortant non filtré.

3. **Absence de DNSSEC**  
   - Risque : les réponses DNS peuvent être modifiées en transit.  
   - Probabilité : Moyenne. Beaucoup de serveurs ne configurent pas DNSSEC par défaut.

4. **Fuite d’informations par transfert de zone**  
   - Risque : un attaquant peut récupérer l’ensemble des hôtes du domaine.  
   - Probabilité : Moyenne à élevée. Surtout si AXFR est autorisé sans restriction.

## 3.6. Services Web

1. **Mauvais contrôle d’accès (ex : filtrage IP insuffisant)**  
   - Risque : certaines zones restreintes peuvent être accessibles publiquement.  
   - Probabilité : Moyenne. Configuration souvent négligée lors du déploiement rapide.

2. **Failles cryptographiques**  
   - Risque : compromission de données, si les bibliothèques ou algorithmes sont faibles ou obsolètes.  
   - Probabilité : Moyenne. Dépend de la veille appliquée sur les dépendances et certificats.

3. **Mauvaise configuration de sécurité**  
   - Risque : ouverture involontaire de failles via des ports exposés, services non patchés, mots de passe par défaut, etc.  
   - Probabilité : Élevée. Les erreurs de configuration sont parmi les vecteurs d’attaque les plus courants.

4. **Surveillance insuffisante (logs, alertes)**  
   - Risque : les attaques ne sont pas détectées, rendant les intrusions silencieuses et prolongées.  
   - Probabilité : Moyenne à élevée. Beaucoup de petites infrastructures ne configurent pas de supervision dès le départ.

## 3.7. Table des risques

| #  | Menace                                                                 | Probabilité         | Impact                                                                 | Estimation du risque | Contre-mesure                                                                 |
|----|------------------------------------------------------------------------|---------------------|------------------------------------------------------------------------|-----------------------|--------------------------------------------------------------------------------|
| 1  | DDoS                                                                   | Faible              | Déni de service temporaire                                             | Faible                | Utilisation d’un reverse proxy / système anti-DDoS                            |
| 2  | Logiciel non mis à jour                                                | Élevée              | Exploitation de failles connues                                        | Élevé                 | Mise en place de politique de mise à jour régulière                           |
| 3  | Panne matérielle                                                       | Moyenne             | Perte de données / indisponibilité                                     | Élevé                 | Sauvegarde régulière, redondance                                              |
| 4  | Accès physique non autorisé                                           | Faible              | Compromission potentielle des données                                  | Moyen                 | Hébergement en datacenter sécurisé (OVH)                                      |
| 5  | Catastrophe naturelle                                                 | Très faible         | Perte de données / infrastructure                                      | Moyen                 | Sauvegardes géographiques / multi-datacenter                                  |
| 6  | Défaillance réseau                                                    | Moyenne à élevée    | Perte de connectivité                                                  | Élevé                 | Plan de reprise réseau, supervision                                           |
| 7  | Incident sécurité physique (ex: incendie)                             | Faible              | Dommages matériels / perte de données                                  | Élevé                 | Sauvegarde hors site, assurance, plan de reprise                              |
| 8  | Exposition du port MariaDB                                            | Moyenne             | Accès non autorisé                                                     | Élevé                 | Restriction du port, firewall                                                  |
| 9  | Mauvaise isolation inter-conteneurs                                   | Élevée              | Accès entre conteneurs compromisés                                     | Élevé                 | Réseaux Docker personnalisés, segmentation                                    |
| 10 | Identifiants en clair                                                 | Moyenne à élevée    | Vol d'identifiants                                                     | Élevé                 | Variables d’environnement sécurisées, vault                                  |
| 11 | Volumes non sécurisés                                                 | Moyenne             | Accès aux fichiers de la DB                                            | Élevé                 | Permissions strictes sur volumes, chiffrement                                 |
| 12 | Utilisation du compte root                                            | Moyenne à élevée    | Contrôle total de la DB en cas de compromission                        | Élevé                 | Création d’utilisateurs dédiés à permissions minimales                        |
| 13 | Volumes non sécurisés                                                 | Moyenne             | Compromission des messages stockés                                     | Élevé                 | Chiffrement des données, contrôle d’accès                                     |
| 14 | Open relay                                                            | Faible à moyenne    | Usage malveillant pour spam                                            | Moyen                 | Restriction du relay à IPs internes / authentification                        |
| 15 | Comptes mail mal sécurisés                                           | Élevée              | Prise de contrôle de boîtes mail                                       | Élevé                 | Politiques de mots de passe forts + MFA                                       |
| 16 | Absence de chiffrement (STARTTLS)                                     | Moyenne             | Interception des identifiants                                          | Élevé                 | Configuration stricte TLS, forçage du STARTTLS                               |
| 17 | SPF / DKIM / DMARC mal configurés                                     | Élevée              | Spoofing, mails refusés                                                | Élevé                 | Outils de validation de configuration mail (Mail-tester, etc.)               |
| 18 | Absence de filtre anti-spam                                           | Moyenne             | Réception massive de spam                                              | Moyen                 | Déploiement de SpamAssassin ou équivalent                                    |
| 19 | Cache poisoning / spoofing                                            | Moyenne             | Détournement vers serveurs malveillants                                | Élevé                 | Serveur DNS à jour + configuration stricte                                    |
| 20 | DNS tunneling                                                         | Faible à moyenne    | Contournement de firewall / exfiltration                               | Moyen                 | Inspection DNS, filtrage applicatif                                          |
| 21 | Absence de DNSSEC                                                     | Moyenne             | Risque de falsification de réponse DNS                                 | Moyen                 | Activer DNSSEC sur serveur + domaine                                          |
| 22 | Transfert de zone non restreint                                       | Moyenne à élevée    | Fuite d’informations réseau internes                                    | Élevé                 | Restriction des requêtes AXFR par IP                                         |
| 23 | Mauvais contrôle d’accès                                              | Moyenne             | Accès non autorisé à des zones sensibles                               | Élevé                 | Contrôle IP, auth renforcée                                                   |
| 24 | Failles cryptographiques                                              | Moyenne             | Compromission de données                                                | Élevé                 | Audit des libs / ciphers / certificats                                        |
| 25 | Mauvaise configuration (ports, patchs, mots de passe)                | Élevée              | Failles facilement exploitables                                        | Élevé                 | Scan régulier (Nessus, OpenVAS), durcissement                                |
| 26 | Absence de logs / monitoring                                          | Moyenne à élevée    | Aucune détection d’attaque en cours                                    | Élevé                 | Centralisation logs, alerting, SIEM                                          |

> ChatGPT : J'ai moi-même écris les riques mais la mise en forme, l'écriture des probabilités et la création du tableau ont été faites par chatGPT. [Lien du prompt](https://chatgpt.com/share/6801f731-0214-8012-a8ba-8160a3bec870)

# 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques

## 4.0. Général

1. DDoS : Utilisation d’un reverse proxy / système anti-DDoS 
2. Logiciel non-mis à jour : Mise en place de politique de mise à jour régulière 

## 4.1. vps

1. Panne matérielle : Sauvegarde régulière, redondance
2. Accès physique non autorisé : Hébergement en datacenter sécurisé (OVH) 
3. Catastrophes naturelles : Sauvegardes géographiques / multi-datacenter  
4. Défaillance de l'infrastructure de réseau : Plan de reprise réseau, supervision 
5. Incidents de sécurité physique : Sauvegarde hors site, assurance, plan de reprise

> ChatGPT : Ne connaissant pas bien le monde de l'hebergement, ChatGPT à rédigé cette liste. [Lien du prompt](https://chatgpt.com/share/6801441b-281c-8012-8859-e461d682b4a1)

## 4.2. Base de données

1. Exposition du port mariadb : Restriction du port, firewall 
2. Mauvaise isolation inter-conteneur : Réseaux Docker personnalisés, segmentation 
3. Identifiants stockés en clair : Variables d’environnement sécurisées, vault
4. Volumes non sécurisés : Permissions strictes sur volumes, chiffrement
5. Utilisation du compte root : Création d’utilisateurs dédiés à permissions minimales

## 4.3. Mailbox 

1. Volumes non sécurisés : Chiffrement des données, contrôle d’accès
2. Open relay : Restriction du relay à IPs internes / authentification
3. Comptes mail mal sécurisés : Politiques de mots de passe forts + MFA

## 4.4. Service mail

1. Absence de chiffrement : Configuration stricte TLS, forçage du STARTTLS
2. Mauvaise configuration des protocoles SPF, DKIM ou DMARC : Outils de validation de configuration mail (Mail-tester, etc.)
3. Abscence d'anti-spam (SpamAssassin) : Déploiement de SpamAssassin ou équivalent

## 4.5. Services dns

1. Injection d'informations falsifiées : Serveur DNS à jour + configuration stricte
2. Tunnelling : Inspection DNS, filtrage applicatif
3. Abscence de DNSSEC : Activer DNSSEC sur serveur + domaine
4. Fuite d'informations par transfert de zone : Restriction des requêtes AXFR par IP

## 4.6. Services web

1. Mauvais contrôle d’accès : Contrôle IP, auth renforcée
2. Failles cryptographiques : Audit des libs / ciphers / certificats
3. Mauvaises configuration de sécurité : Scan régulier (Nessus, OpenVAS), durcissement
4. Surveillance insuffisance : Centralisation logs, alerting, SIEM

# 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

## 5.1. Evaluation des métriques (RPO, RTO)
### 5.1.1 Recovery Point Objective (RPO)

> **Définition** \
> Durée maximum de données que l’organisation accepte de perdre lors d’une panne. La définition de cette métrique permettra notamment de définir une politique de backup adéquate.

Dans notre cas, l'entreprise fictive "woodytoys" n'a que très peu de données et celles-ci sont en partie statiques. La base de donnée est statique et n'a donc pas de RPO. Il suffit de stocker un backup des données sur un site différent et de récupérer ce backup si la db est corrompue. Pour ce qui est des mailbox, une perte de données serait compromettante pour les utilisateurs. Il est donc primordiale de fixer un RPO et de réaliser des backup régulier. Son RPO pourait être de 24h.

### 5.1.2. Recovery Time Objective

> **Définition** \
> Il s’agit de la durée maximum admissible d’indisponibilité d’un système informatique. Cette durée inclura la détection, l’analyse, la réaction et la mise en oeuvre des plans de secours, jusqu’au rétablissement du fonctionnement de la ressource considérée.

Dans notre cas, aucun service nécessite de disponibilité critique. N'ayant aucun réel client, nos services doivent seulement être accessibles lors des démos. Il est tout de même préférable d'avoir un RTO, le plus court possible. Pour notre besoin, un RTO de 2h serait correct.

## 5.2. Détection

Il est nécessaire d'avoir des outils dans les contre-mesures permettant la surveillance du trafic et la prévention d'intrusions.

## 5.3. Réaction

Cette étape n'est possible qu'après la détection de l'attaque. Cette procédure doit permettre la mobilisation des personnes et des outils nécessaires, en situation d’urgence. L’objectif est de minimiser les dégâts de l’attaque.

## 5.4. Récupération

En parallèle de l'étape de réaction, il est nécessaire de tout faire pour rétablir le bon fonctionnement de l'organisation. Cela peut s’effectuer par exemple en basculant sur des infrastructures de backup, ou en restaurant des sauvegardes pour remplacer des données perdues ou altérées.

# 6.Evaluer et maintenir les contre-mesures

Pour maintenir une bonne sécurisation de l'infrastructure dans le temps, un processus d'analyse et de remise en question régulière est nécessaire.

Il faudra veiller à adapter les processus de contre-mesures à l'écolution des menaces tout en s'assurant de leur bon fonctionnement au jour le jour.

