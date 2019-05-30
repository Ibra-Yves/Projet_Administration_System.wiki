L'image que nous avons utilisé pour l'installation de VoIP est:

> `docker pull projetadmin/adminprojetrep:voip`

Pour lancer l'image il faut taper cette commande:

> `docker run -dti --name=voip -p 5060:5060/udp -p 5060:5060/tcp -p 4569:4569/udp -p 4569:4569/tcp  projetadmin/adminprojetrep:voip`

Voici les 4 fichiers que nous avons modifié dans le container, ils se trouvent  dans le dossier /etc/asterisk:

1. [users.conf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/VoIP/config/users.conf)  est un fichier permettant de créer des utilisateurs 
2. [extensions.conf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/VoIP/config/extensions.conf) va nous servir à configurer le Dialplan
3. [sip.conf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/VoIP/config/sip.conf) Utiliser pour la configuration générale
4. [voicemail.conf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/VoIP/config/voicemail.conf) Configuration de voicemail