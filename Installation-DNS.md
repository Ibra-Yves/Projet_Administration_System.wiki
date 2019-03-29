## DNS

DNS (Domain Name system) permet d'établir la correspondance entre le nom de domaine et son adresse IP à l'aide du service TCP/IP.
Pour accéder à nos sites, il faut tout simplement écrire "www.wt14.ephec-ti.be" et non l'adresse IP.
<hr>

### Installation 

Nous avons décidés de prendre une image docker du dockerHub déjà existentielle et travailler avec BIND9.

> sameersbn/bind:9.11.3-20190315

Commannde pour contruire l'image de Bind sur le dockerHub:

> sudo docker pull sameersbn/bind:9.11.3-20190315

Avec la commande run, nous allons lancer le container:

> sudo docker run --name bind -d --restart=always \ --publish 53:53/tcp --publish 53:53/udp - v
> /home/maxime/bind/:/data/sameersbn/bind:9.11.3-20190315

Commande pour entrer dans le container docker:

> sudo docker exec -ti bind bash

<hr>
