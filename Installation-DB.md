On commence par télécharger cette image:

> `sudo docker pull mysql:latest`

Puis, on faut créer le container à l'aide de cette commande:

> `sudo docker run --name=mysql -e MYSQL_ROOT_PASSWORD=XXX -d -p 3306:3306 mysql:latest`

Et pour lancer le container:

> `sudo docker exec -ti mysql bash`