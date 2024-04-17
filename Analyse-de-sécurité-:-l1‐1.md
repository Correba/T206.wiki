1TL1 - HUYBRECHTS Louis ; TROONBEECKX Hugo ; VERBIEST Mateo
Cette analyse de sécurité porte sur le sous-domaine l1-1.ephec-ti.be du groupe 1 du cours T206 - Administration Systèmes et Réseaux II.

# Identification des membres du groupe

Nom               | Pseudo Github  
------------------| -------------  
HUYBRECHTS Louis  | Nini1551
TROONBEECKX Hugo  | hugotnbx
VERBIEST Mateo    | Correba

# Schémas réseau

![Schéma réseau - Analyse de sécurité](https://github.com/Correba/T206/assets/145661967/05276225-f3cf-43cc-92f1-719c8ae40622)

# Identification des biens à protéger
## Hôte Docker (VPS)
Le serveur de nom est hébergé sur un VPS du fournisseur OVH fourni dans le cadre du cours T206 - Administration Systèmes et Réseaux II à VERBIEST Mateo.  
**Adresse IP** : 54.37.8.13  
**Nom du VPS** : vps-0b7ac9ac.vps.ovh.net

## Serveur DNS
Le sous-domaine DNS à sécuriser est **l1-1.ephec-ti.be**. Il est sous-domaine du domaine DNS propre au cours **ephec-ti.be** géré par les professeurs du cours.  
Le sous-domaine DNS est hébergé via un conteneur Docker dédié qui est ouvert sur les ports 53 TCP/UDP pour la gestion DNS et 853 TCP pour la gestion DNS encapsulée par TLS. Les mêmes ports sont respectivement ouverts sur le VPS Hôte. Pour la vérification des certificats TLS du DNS un volume a été mis en place pour lier le répertoire _/etc/letsencrypt_ du conteneur et le répertoire _/certificate_ de l'hôte.

## Serveur web 
Le serveur web héberge deux sites web ([www.l1-1.ephec-ti.be](https://www.l1-1.ephec-ti.be) et [blog.l1-1.ephec-ti.be](https://blog.l1-1.ephec-ti.be)) et une base de donnée. Le serveur web est, lui-même, hébergé sur trois conteneurs Docker.  
  
Un premier conteneur sert d'API et est ouvert sur les ports 80 pour la connexion HTTP et 443 pour la connexion HTTPS (HTTP encapsulé par TLS). Il est lié à un réseau 'api' afin de communiquer avec les autres conteneurs. Pour la vérification des certificats TLS du DNS un volume a été mis en place pour lier le répertoire _/etc/letsencrypt_ du conteneur et le répertoire _/certificate_ de l'hôte. Pour récupérer les pages HTML des différentes pages des sites web, un volume a été mis en place pour lier le répertoire _/var/www/html_ du conteneur et le répertoire _/web/html_ de l'hôte.  
  
Un deuxième conteneur sert à la liaison, fait sous PHP entre l'API et la base de données. Il est lié à deux réseaux 'api' et 'db' afin de communiquer avec les autres conteneurs. Pour récupérer la pages PHP des différentes pages des sites web, un volume a été mis en place pour lier le répertoire _/var/www/html_ du conteneur et le répertoire _/web/html_ de l'hôte.  
  
Un troisième conteneur sert à la création et gestion de la base de données, sous MariaDB. Il est lié à un réseau 'db' afin de communiquer avec les autres conteneurs. Pour communiquer la base de données et récupérer la configuration de celle-ci, deux volumes ont été mis en place pour les lier respectivement les répertoire _/docker-entrypoint-initdb.d_ et _/etc/mysql/conf.d/my-resolve.cnf_ du conteneur avec les répertoires _/web/db/sql_ et _/web/db/conf/my-resolve.cnf_ de l'hôte.

## Serveur mail
Le serveur mail, de nom **mail.l1-1.ephec-ti.be**, héberge plusieurs adresses mails.  
  
Le sous-domaine DNS est hébergé via un conteneur Docker dédié qui est ouvert sur les ports 25 pour la connexion SMTP, 143 pour la connexion IMAP4, 465 pour la connexion ESMTP, 587 pour la connexion ESMTP encapsulé TLS, 993 pour la connexion IMAP4 encapsulée TLS. Les mêmes ports sont respectivement ouverts sur le VPS Hôte. Pour la vérification des certificats TLS du DNS, un volume a été mis en place pour lier le répertoire _/etc/letsencrypt_ du conteneur et le répertoire _/certificate_ de l'hôte. Pour récupérer l'heure locale de la machine hôte, un volume a été mis en place pour lier le répertoire _/etc/localtime_ du conteneur et le répertoire _/etc/localtime_ de l'hôte. Pour transférer toutes les données liées spécifiquement au serveur mail, de nombreux volumes sont mis en place pour lier le conteneur et le répertoire _/mail/docker-data/dms_ de l'hôte.

# Liste des vulnérabilités et menaces pesant sur ces biens
  
# Evaluation des risques
## Serveur DNS
| Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------ | ----------- | ------ | -------------------- | ------------- |
| ID spoofing (5.2.1) | Faible | Fort | Moyen| DNSSEC |
| Cache Poisoning (5.2.1) | Faible | Fort | Moyen| DNSSEC |
| DOS (Deni Of Service) (5.2.2) | Moyenne | Fort | Elevé | Serveur de backup |

## Serveur web
| Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------ | ----------- | ------ | -------------------- | ------------- |
| DOS (Deni Of Service) (5.2.2) | Moyenne | Fort | Elevé | Serveur de backup |
| Mauvais contrôle d'accès (6.2) | Moyenne | Fort | Elevé | Filtrage d'accès et isolation des services |
| Faille cryptographique (6.2) | Haute | Moyen | Elevé | Mise à jour et sécurisation HTTPS |
| Attaque par injection | Faible | Fort | Moyen | Sécurisation des champs inputs et requête paramètre |
| Scripting inter site (XSS) | Faible | Moyen | Moyen | Mise à jour, surveillance et pare-feu adéquat |

## Serveur mail
| Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------ | ----------- | ------ | -------------------- | ------------- |
| DOS (Deni Of Service) (5.2.2) | Moyenne | Fort | Elevé | Serveur de backup |
| Mauvais contrôle d'accès (6.2) | Moyenne | Fort | Elevé | Filtrage d'accès |
| Faille cryptographique (6.2) | Haute | Moyen | Elevé | Mise à jour et encryption TLS |
| Faille de confidentialité (7.2) | Moyenne | Moyen | Moyen | Encryption TLS et filtrage d'accès |
| Intégrité des données (7.2) | Haute | Fort | Elevé | Encryption TLS |
| Intégrité des serveur (7.2) | Moyenne | Fort | Elevé | Pare-feu, DMZ, gestion d'accès et validation des configuration |
| Spam (7.2) | Haute | Fort | Très elevé | Filtrage des mails |
  
# Choix et mise en œuvre des contre-mesures pour contrer les risques

# Prévision des risques résiduels et organisation de la réaction en cas d’incident (détection, réaction et récupération)

# Evaluation et maintien les contre-mesures