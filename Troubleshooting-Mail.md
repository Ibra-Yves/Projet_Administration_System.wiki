En cas de problème avec le service Mail, il faut aller voir les logs dans ce script > `.setup.sh`. Et les commandes ci-dessous nous permettrons d'avoir plus d'informations:

> `./setup.sh debug fetchmail`

> `./setup.sh debug fail2ban [<unban> <ip-address>]`

> `./setup.sh debug show-mail-logs`

> `./setup.sh debug inspect`

> `./setup.sh debug login <commands>`


Nous pouvons aussi nous rendre sur ce site [Mail_tester](https://www.mail-tester.com/), envoyer un mail sur l'adresse qui sera afficher et quelques instant après, nous aurons toutes les informations. 

https://hunter.io/verify/contact@wt14.ephec-ti.be
https://mxtoolbox.com/SuperTool.aspx?orktools#