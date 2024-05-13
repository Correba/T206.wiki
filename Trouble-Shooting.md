# Déconnexion de la cache Redis
## Observation du problème
Au bout d'un certain temps d'utilisation de la page "Woody Stuff", quand un calcul lourd est demandé, celui-ci ne se produit pas. Il en est de même pour toutes les requêtes liées à la cache (demande d'un calcul léger, ajout d'un produit, demande du dernier produit, commande d'un produit et vérification de l'identifiant de la commande).


## Identification du problème
Cette partie présente comment le problème a été identifié. Pour chaque outil / commande utilisée, un sous-chapitre présentera cette outil et ce qu'il nous a permit d'analyser.

### Docker service ls
`docker service ls` permet d'afficher des informations concernant l'ensemble des services du Docker swarm actuel. Les informations affichés pour chaque service sont leur identifiant, leur nom, leur mode actuel, le nombre de replicas total du service comparé au nombre de replicas en ligne, le nom de l'image utilisée et les ports ouverts.  
  
Dans notre cas, aucun service n'a crashé. Le problème ne vient donc pas des services ou des conteneurs Docker.  
  
<br><img width="894" alt="service-ls" src="https://github.com/Correba/T206/assets/132346999/e89a62d7-7309-4cb1-95b5-5287adaa7a7c"><br>

### Docker service logs
* Redis
<br><img width="1200" alt="service-logs-redis" src="https://github.com/Correba/T206/assets/132346999/10a7d79f-6dbb-4e80-b85c-a0819c6633e4"><br>
* API
<br><img width="1200" alt="service-logs-api-1" src="https://github.com/Correba/T206/assets/132346999/3211a3eb-f1ad-4c93-a9a9-9f388a4fe8fb"><br>
<br><img width="1200" alt="service-logs-api-2" src="https://github.com/Correba/T206/assets/132346999/88028aca-a4e5-4e9a-a8e6-be1fdd35a0cc"><br>

### Docker service inspect
* Redis
<br><img width="497" alt="service-inspect-redis" src="https://github.com/Correba/T206/assets/132346999/87f39d7a-ecd7-4bd7-82c0-1bd699b5ab15"><br>
* API (IP)
<br><img width="453" alt="service-inspect-api-ip" src="https://github.com/Correba/T206/assets/132346999/05921794-f6aa-4f50-89f5-1fa13bca7e69"><br>
* API (Networks)
<br><img width="399" alt="service-inspect-api-networks" src="https://github.com/Correba/T206/assets/132346999/7f22b042-e228-47a6-9b19-28b9b34eff8d"><br>

### Traces Wireshark

![WIreshark_requests_fail](https://github.com/Correba/T206/assets/145661967/761be076-1538-4b17-b051-aa8864c5a6d7)
![Wireshark_fail](https://github.com/Correba/T206/assets/145661967/2cc17039-37db-4988-a528-405ab88d340d)

## Analyse des symptômes, identification et explication du problème
<br><img width="600" alt="python_main_redis" src="https://github.com/Correba/T206/assets/132346999/b94644e1-fa13-4d25-a839-91846b63ef47"><br>

## Correction du problème et validation de la solution
<br><img width="600" alt="python-main-redis-fixed-1" src="https://github.com/Correba/T206/assets/132346999/14874434-2284-4cad-bb1f-e96afe971777"><br>
<br><img width="600" alt="python-main-redis-fixed-2" src="https://github.com/Correba/T206/assets/132346999/1f0ac65f-2e97-45b5-857b-96c6604864f2"><br>
<br><img width="600" alt="python-main-redis-fixed-3" src="https://github.com/Correba/T206/assets/132346999/6b38a678-dbc2-4f19-9ad3-545c91807374"><br>
<br><img width="600" alt="python-main-redis-fixed-4" src="https://github.com/Correba/T206/assets/132346999/5eb8f186-b98f-4b56-ba74-e39017927d50"><br>

### Traces Wireshark

![Wireshark_requests_success](https://github.com/Correba/T206/assets/145661967/4ad52822-2af7-4c1a-999b-dc2da0451cf0)
![Wireshark_success](https://github.com/Correba/T206/assets/145661967/d55f6048-3971-428d-8e90-a10b0fe57c50)


