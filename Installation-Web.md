
## Web

Après avoir hésité entre Apache et Nginx, nous avons fini par choisir Nginx comme server web pour gérer nos trois sites

* b2b => Site de vente des produits
* www => Site qui présente l'entreprise
* intranet => Site qui est uniquement accessible aux employés

### Installation du server Web

commande pour lancer l'image docker:

> `docker run --name nginx -p 80:80 -p 443:443 -v /home/maxime/siteWeb:/usr/share/nginx/html:rw -d nginx`

les pages html on été créé dans les sous dossier /www /b2b et /intranet.
Pour configurer, il faut d'abord se rendre dans le docker à l'aide de la commande:

> `sudo docker exec -ti ngnix bash`

puis ouvrir la config avec nano ou n'importe quel éditeur de texte  > `sudo nano /etc/nginx/conf.d/default/conf`

Et pour terminer, remplacer l'ancienne config par celle-ci dessous :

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




