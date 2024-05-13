# Déconnexion de la cache Redis

## Observation du problème

Après une certaine période d'inactivité sur la page "Woody Stuff", la connexion à la cache Redis est perdue. En conséquence, les requêtes associées à la cache telles que le "Heavy computation" et le "Get last product" renvoient une erreur 500 (Internal Server Error).

## Analyse des symptômes, identification et explication du problème

Cette partie présente comment le problème a été identifié. Pour chaque outil / commande utilisée, un sous-chapitre présentera cette outil et ce qu'il nous a permit d'analyser.

### Docker service ls

`docker service ls` permet d'afficher des informations concernant l'ensemble des services du Docker swarm actuel. Les informations affichés pour chaque service sont leur identifiant, leur nom, leur mode actuel, le nombre de replicas total du service comparé au nombre de replicas en ligne, le nom de l'image utilisée et les ports ouverts.  
  
Dans notre cas, aucun service n'a crashé. Le problème ne vient donc pas des services ou des conteneurs Docker.  
  
<br><img width="894" alt="service-ls" src="https://github.com/Correba/T206/assets/132346999/e89a62d7-7309-4cb1-95b5-5287adaa7a7c"><br>

### Traces Wireshark

Dans cette trace Wireshark, on peut voir qu’au début, les requêtes effectuées (ici le "Heavy computation") aboutissent avec succès. Le code de réponse 200 (OK) nous indique que les données ont été récupérées dans la cache sans problème. 

On peut également remarqué qu’au bout d’un certain temps, les réponses aux requêtes changent et contiennent le code 500 (INTERNAL SERVER ERROR) indiquant qu’il y a un problème avec le serveur cache Redis. Les requêtes ne sont donc plus une réussite. 

![WIreshark_requests_fail](https://github.com/Correba/T206/assets/145661967/761be076-1538-4b17-b051-aa8864c5a6d7)

Dans ce détail de l’un des paquets dont la requête n’a pas aboutie, on peut clairement voir que le serveur renvoie un code de réponse 500 suite à la requête effectuée sur l’URI "http://swarm.l1-1.ephec-ti.be/api/misc/heavy?name=".

![Wireshark_fail](https://github.com/Correba/T206/assets/145661967/2cc17039-37db-4988-a528-405ab88d340d)

## Docker service logs
`docker service logs <service_name>` affiche l'historique des logs d'un certain service. La commande permet ainsi de voir les potentielles erreurs afin de déterminer de quel service provient le problème.  

* Redis  
  
En analysant le service `stack_redis`, aucune erreur n'est détectée. Le service de cache est d'ailleurs prête à accepter les connexions.   
<br><img width="1200" alt="service-logs-redis" src="https://github.com/Correba/T206/assets/132346999/10a7d79f-6dbb-4e80-b85c-a0819c6633e4"><br>  

* API
  
En analysant le service `stack_api`, un problème est détecté. L'API ping renvoit un code HTTP 200 avec en suivi un message d'erreur provenant du code build-in du package de cache redis de python. L'erreur est `TimeoutError: [Errno 110] Connection timed out`. Il en est suivi une réponse HTTP de code 500 de l'API misc. Une erreur serveur a donc bien lieu.  
  
L'erreur provient d'une déconnexion du service d'API à la cache Redis.  
<br><img width="1200" alt="service-logs-api-1" src="https://github.com/Correba/T206/assets/132346999/3211a3eb-f1ad-4c93-a9a9-9f388a4fe8fb"><br>
<br><img width="1200" alt="service-logs-api-2" src="https://github.com/Correba/T206/assets/132346999/88028aca-a4e5-4e9a-a8e6-be1fdd35a0cc"><br>

### Docker service inspect
`docker service inspect <service_name>` affiche sous forme d'objet JSON des informations détaillées à propos du service précisé. Le service API étant directement lié avec la cache Redis avec un network, les deux services seront ici inspectés pour voir si la connection concorde bien. 
  
* Redis
  
En analysant les clés "Networks" et "Endpoint/VirtualIPs" de l'inspection du service `stack_redis`, qui correspondent respecivement aux réseaux du service et aux IPs virtuels utilisés par ce même service au sein du réseau, on observe l'existence d'un réseau identifié "ik69pip48tds72ig74ok6vyve" pour lequel le service est identifié en tant que "redis" à l'adresse 10.0.180.2/24.  
  
<br><img width="497" alt="service-inspect-redis" src="https://github.com/Correba/T206/assets/132346999/87f39d7a-ecd7-4bd7-82c0-1bd699b5ab15"><br>  
  
* API
  
Au sein de l'inspection du service `stack-api`, il est bien confirmé la connexion avec le même réseau identifié "ik69pip48tds72ig74ok6vyve" mais cette fois-ci à l'adresse 10.0.180.5/24. Les deux adresses appartiennent bien au même réseau IPv4 (10.0.180.0/24). Le service est danc ce réseau nommé "api".  
  
Le problème ne vient pas ici de la connexion entre les services.  
  
<br><img width="453" alt="service-inspect-api-ip" src="https://github.com/Correba/T206/assets/132346999/05921794-f6aa-4f50-89f5-1fa13bca7e69"><br>
<br><img width="399" alt="service-inspect-api-networks" src="https://github.com/Correba/T206/assets/132346999/7f22b042-e228-47a6-9b19-28b9b34eff8d"><br>

### Initialisation de la connexion à la cache Redis 

Ces deux lignes de code sont utilisées pour configurer et initialiser une connexion à la cache Redis.

La première ligne récupère la valeur de la variable d’environnement REDIS_HOST. Cette variable contient le nom d’hôte du serveur Redis.

La seconde ligne permet d’initialiser la connexion à la cache Redis via le nom d’hôte récupéré juste avant. La connexion est établie via le port par défaut de Redis (6379).
La variable « cache » pourra ensuite être utilisé pour mettre ou récupérer des données en cache ou d’autre opérations.

<br><img width="600" alt="python_main_redis" src="https://github.com/Correba/T206/assets/132346999/b94644e1-fa13-4d25-a839-91846b63ef47"><br>

## Correction du problème et validation de la solution

Pour résoudre le problème de connexion entre notre service API et le service cache Redis, nous avons effectué quelques ajustements stratégiques dans notre processus d'initialisation de la connexion.

Auparavant, l'API initialisait la connexion à Redis dès son démarrage. Cependant, cette approche présentait des inconvénients, notamment une utilisation de ressources potentiellement inutile lorsque la connexion n'était pas immédiatement requise. Pour remédier à cela, nous avons opté pour une initialisation différée de la connexion, en laissant la variable de connexion (appelée "cache") être initialement vide.

Désormais, la connexion à Redis est établie uniquement lorsque nécessaire, ce qui optimise l'utilisation des ressources et améliore la réactivité globale du système.

En plus de ce changement fondamental, nous avons introduit deux nouvelles fonctions pour gérer la connexion à la cache Redis :

1. is_redis_available() : Cette fonction est chargée de vérifier la disponibilité et la connectivité de la cache. Elle effectue une vérification pour s'assurer que la connexion à Redis peut être établie avec succès.

2. connect_to_redis() : Cette fonction tente de se connecter à la cache Redis et vérifie que l'opération se déroule sans problème. Si la connexion réussit, la fonction retourne True. Cependant, si la connexion échoue, elle réessaye jusqu'à trois fois avant de retourner False, garantissant ainsi une tentative de connexion robuste et résiliente.

<br><img width="600" alt="python-main-redis-fixed-1" src="https://github.com/Correba/T206/assets/132346999/14874434-2284-4cad-bb1f-e96afe971777"><br>

Afin d'optimiser les performances de notre API sur la route "/api/misc/heavy" qui utilise la fonction get_heavy, nous avons apporté des ajustements significatifs pour intégrer une gestion efficace de la connexion à la cache Redis.

La fonction get_heavy est responsable de récupérer le paramètre "name" de la requête HTTP de l'API, puis effectue un calcul intensif avant de renvoyer un résultat composé de l'heure actuelle et d'une valeur retournée par une autre fonction, utilisant "name" comme paramètre.

Pour garantir une connexion fiable à la cache Redis, nous avons modifié notre approche de la manière suivante :

1. Tout d'abord, nous appelons la fonction redis_connect pour établir la connexion à Redis. Nous vérifions ensuite si la connexion a réussi.

2. Si la connexion à la cache Redis réussit, nous recherchons la valeur calculée dans la cache. Si la cache renvoie une valeur, nous la récupérons et la retournons immédiatement comme réponse au client, évitant ainsi le calcul lent et réduisant la charge sur le système.

3. Cependant, si la cache ne retourne rien ou si nous n'avons pas réussi à nous connecter à la cache, nous procédons au calcul lent comme avant. Après avoir obtenu le résultat du calcul, nous tentons d'écrire ce résultat dans la cache pour une utilisation ultérieure, puis renvoyons la réponse au client.

<br><img width="600" alt="python-main-redis-fixed-2" src="https://github.com/Correba/T206/assets/132346999/1f0ac65f-2e97-45b5-857b-96c6604864f2"><br>

Pour améliorer la gestion des produits dans notre API, nous avons effectué des ajustements significatifs dans la fonction add_product, qui est responsable de traiter les demandes sur la route "/api/products".

Désormais, une fois que la fonction add_product récupère la valeur du produit à partir de la requête HTTP, elle entreprend une démarche proactive pour garantir la fraîcheur des données stockées dans la cache Redis.

Voici comment cela fonctionne :

1. Lorsque la fonction add_product récupère la valeur du produit à partir de la requête HTTP, elle tente immédiatement de se connecter à Redis en utilisant la fonction redis_connect.

2. Si la connexion à Redis réussit, cela signifie que nous avons accès à la cache et nous pouvons donc procéder à la mise à jour des données.

3. Dans ce cas, la fonction add_product efface toute référence préexistante à ce produit dans la cache. Cela garantit que seule la référence du produit le plus récent est stockée dans la cache.

4. Une fois que la mise à jour de la cache est effectuée avec succès, la fonction add_product termine son exécution, assurant ainsi l'intégrité des données dans la cache Redis.

<br><img width="600" alt="python-main-redis-fixed-3" src="https://github.com/Correba/T206/assets/132346999/6b38a678-dbc2-4f19-9ad3-545c91807374"><br>

Pour optimiser la gestion des produits dans notre API, nous avons revu la fonction get_last_product, utilisée sur la route "/api/products/last", afin de garantir une connexion préalable à la cache Redis avant d'effectuer toute opération.

Voici le processus que nous avons mis en place :

1. Lorsque la fonction get_last_product est invoquée, elle tente d'abord de se connecter à la cache Redis.

2. Si la connexion à la cache réussit, la fonction get_last_product recherche alors le dernier produit dans la cache. Si un produit est trouvé dans la cache, il est immédiatement retourné au client.

3. Cependant, si la connexion à la cache échoue ou si aucun produit n'est trouvé dans la cache, la fonction get_last_product effectue une opération plus lente dans la base de données pour récupérer le dernier produit.

4. Une fois que le dernier produit est récupéré avec succès dans la base de données, il est ajouté à la cache pour une utilisation future.

5. Enfin, la fonction get_last_product retourne le dernier produit récupéré, que ce soit à partir de la cache ou de la base de données, au client.

<br><img width="600" alt="python-main-redis-fixed-4" src="https://github.com/Correba/T206/assets/132346999/5eb8f186-b98f-4b56-ba74-e39017927d50"><br>

En adoptant cette approche cohérente à travers les multiples routes de notre API, nous nous assurons désormais que la connectivité à la cache Redis est établie avant toute tentative de requête, garantissant ainsi des performances optimales et une disponibilité constante des données pour nos utilisateurs.

### Traces Wireshark

Pour vérifier que les changement sont correctement implémentés, on effectue de nouvelles traces Wireshark afin de vérifier si la connexion avec le serveur de cache Redis reste stable. 

Nous avons ici réalisé plusieurs requêtes à des intervalles différents pour vérifier que la connexion avec le serveur de cache Redis ne se coupe plus au bout d’un certain temps. Toutes les requêtes sont une réussite. Le code de réponse 200 (OK) nous indique que les données ont été récupérées dans la cache sans problème. 

![Wireshark_requests_success](https://github.com/Correba/T206/assets/145661967/4ad52822-2af7-4c1a-999b-dc2da0451cf0)

Dans le détail de ce paquet, on peut clairement voir que le serveur renvoie un code de réponse 200 suite à la requête effectuée sur l’URI "http://swarm.l1-1.ephec-ti.be/api/misc/heavy?name=".

Ces résultats montrent que les changements qui ont été apportés ont permis de résoudre le problème de déconnexion qui était rencontré auparavant. La connexion avec le serveur de cache Redis reste stable.

![Wireshark_success](https://github.com/Correba/T206/assets/145661967/d55f6048-3971-428d-8e90-a10b0fe57c50)