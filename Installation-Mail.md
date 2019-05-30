## Mail
### Postfix
Nous avons décidé de travailler avec Postfix qui est un serveur de messagerie électronique qui permet l'envoi des mails.

> `apt -get install postfix -y`

### Dovecot 
Quant à la réception des mails envoyé via Postfix, nous avons choisi de travailler avec Dovecot. 

> `apt -get install dovecot-common dovecot -imapd`

### Installation 
Lors de l'installation de ceux-ci nous avons du faire des modifications dans les fichiers ci-dessous: 

* [Fichiers POSTFIX](https://github.com/Ibra-Yves/Projet_Administration_System/tree/master/Mail/Postfix)

I. Dans le fichier [main.cf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/Mail/Postfix/main.cf)


* [Fichiers DOVECOT](https://github.com/Ibra-Yves/Projet_Administration_System/tree/master/Mail/Dovecot)


I. Dans le fichier [10-ssl.conf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/Mail/Dovecot/10-ssl.conf)


II. Dans le fichier [10-auth.conf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/Mail/Dovecot/10-auth.conf)

III. Dans le fichier [10-master.conf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/Mail/Dovecot/10-master.conf)

IIII. Dans le fichier [10-mail.conf](https://github.com/Ibra-Yves/Projet_Administration_System/blob/master/Mail/Dovecot/10-mail.conf)












