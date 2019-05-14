L'image que nous avons utilisé pour l'installation de VoIP est:

> `docker pull matiuso/debisterisk`

Pour lancer l'image il faut taper cette commande:

> `docker run -dti --name=voip -p 5060:5060/udp matiuso/debisterisk`