1TL1 - HUYBRECHTS Louis ; TROONBEECKX Hugo ; VERBIEST Mateo
Cette analyse de sécurité porte sur le sous-domaine l1-1.ephec-ti.be du groupe 1 du cours T206 - Administration Systèmes et Réseaux II.

# Identification des biens à protéger
## Hôte Docker (VPS)
Le serveur de nom est hébergé sur un VPS du fournisseur OVH fourni dans le cadre du cours T206 - Administration Systèmes et Réseaux II à VERBIEST Mateo.  
**Adresse IP** : 54.37.8.13  
**Nom du VPS** : vps-0b7ac9ac.vps.ovh.net

## Serveur DNS
Le sous-domaine DNS à sécuriser est **l1-1.ephec-ti.be**. Il est sous-domaine du domaine DNS propre au cours **ephec-ti.be** géré par les professeurs du cours.  
Le sous-domaine DNS est hébergé via un conteneur Docker dédié et est en contact avec la machine hôte sur les ports 53 TCP/UDP pour la gestion DNS et 853 TCP pour la gestion DNS encapsulée par TLS. Les mêmes ports sont respectivement utilisés sur le VPS Hôte. Pour la vérification des certificats TLS du DNS un volume a été mis en place pour lier le répertoire _/etc/letsencrypt_ du conteneur et le répertoire _/certificate_ de l'hôte.

## Serveur web 
Le serveur web héberge deux sites web (**www.l1-1.ephec-ti.be** et **blog.l1-1.ephec-ti.be**) et une base de donnée. Chacun ont un container Docker dédié.

## Serveur mail

# Liste des vulnérabilités et menaces pesant sur ces biens

# Evaluation des risques

# Choix et mise en œuvre des contre-mesures pour contrer les risques

# Prévision des risques résiduels et organisation de la réaction en cas d’incident (détection, réaction et récupération)

# Evaluation et maintien les contre-mesures