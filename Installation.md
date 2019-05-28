Pour l'installation du partage des fichiers, il faut tout d'abord, télécharger cette image:

> `sudo docker push projetadmin/adminprojetrep:samba`

Ensuite, installer le container à l'aide de cette commande:

> `sudo docker run --name=samba -d -p 140:140 -p 446:446 projetadmin/adminprojetrep:samba`


Et pour finir, taper cette commande pour entrer dans le container:

> `sudo docker exec -ti samba bash`