## DNS

DNS (Domain Name system) permet d'établir la correspondance entre le nom de domaine et son adresse IP.
Pour accéder à nos sites, il faut tout simplement écrire "www.wt14.ephec-ti.be" et non les adresses IP.
<hr>

### Installation 

Nous avons décidés de prendre une image docker du dockerHub déjà existentielle et travailler avec BIND9.

> sameersbn/bind:9.11.3-20190315

Commannde pour contruire l'image de Bind sur le dockerHub:

> sudo docker pull sameersbn/bind:9.11.3-20190315

Avec la commande run, vous allez lancer le container:

> sudo docker run --name bind -d --restart=always \ --publish 53:53/tcp --publish 53:53/udp - v
> /home/maxime/bind/:/data/sameersbn/bind:9.11.3-20190315

Commande pour entrer dans le container docker:

> sudo docker exec -ti bind bash

<hr>

## Web

Après avoir hésité entre Apache et Nginx, nous avons fini par choisir Nginx comme server web pour gérer nos trois sites

* b2b
* www
* intranet 

### Installation du server Web

commande pour lancer l'image docker:

> docker run --name nginx -p 80:80 -p 443:443 -v /home/maxime/siteWeb:/usr/share/nginx/html:rw -d nginx

les pages html on été créé dans les sous dossier /www /b2b et /intranet.
Pour configurer, il faut d'abord se rendre dans le docker à l'aide de la commande:

> sudo docker exec -ti ngnix bash

puis ouvrir la config avec nano  > sudo nano /etc/nginx/conf.d/default/conf

Et pour terminer, remplacer l'ancienne config par celle ci dessous

<pre>
<code>
server {
        listen [::]:80 default_server;
        listen 80 default_server;
        root /usr/share/nginx/html/www;
        index index.html index.htm;
        server_name www.wt14.ephec-ti.be;
        location / {
                try_files $uri $uri/ =404;
        }
}

server {
         listen 80;

         root /usr/share/nginx/html/intranet;
         index index.html index.htm;

         server_name intranet.wt14.ephec-ti.be;

         location / {
                allow 51.77.203.64;
                deny all;

         }

 }

server {
        listen 80;

        root /usr/share/nginx/html/b2b;
        index index.php index.html index.htm;

        server_name b2b.wt14.ephec-ti.be;
}


</code>
</pre>




