## DNS

DNS (Domain Name system) permet d'établir la correspondance entre le nom de domaine et son adresse IP à l'aide du service TCP/IP.
Pour accéder à nos sites, il faut tout simplement écrire "www.wt14.ephec-ti.be" et non l'adresse IP.
<hr>

### Installation 

Nous avons décidés de prendre une image docker du dockerHub déjà existentielle et travailler avec BIND9.

> `sameersbn/bind/`

Commannde pour contruire l'image de Bind sur le dockerHub:

> `sudo docker pull sameersbn/bind`

Avec la commande run, nous allons lancer le container:

> `sudo docker run --name bind -d --restart=always \ --publish 53:53/tcp --publish 53:53/udp - v
> /home/maxime/bind/:/data/sameersbn/bind:latest`

Commande pour entrer dans le container docker:

> `sudo docker exec -ti bind bash`

<hr>

### Configuration 

Le serveur BIND a été configurée en ligne de commande et nous avons modifié trois fichiers : 

* [Fichiers BIND](https://github.com/Ibra-Yves/Projet_Administration_System/tree/master/DNS)

I. Dans le fichier named.conf.local [click here](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/DNS/named.conf.local) 
nous avons ajouté une zone de type master.

II. Dans le fichier named.conf.options [click here](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/DNS/named.conf.options)
nous avons ajouté l'option listen-on

III. Dans le fichier db.wt14.ephec-ti.be [click here](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/DNS/zones/db.wt14.ephec-ti.be)
Il s'agit du fichier db du groupe 14

### RELOAD

> `/etc/init.d/bind9 reload`





