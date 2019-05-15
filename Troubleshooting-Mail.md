En cas de problème avec le service Mail, il faut se rendre dans: > /etc/.setup.sh ensuite, vous pouvez allez dans la partie debug: 


> `./setup.sh debug fetchmail`
> `./setup.sh debug fail2ban [<unban> <ip-address>]`
> `./setup.sh debug show-mail-logs`
> `./setup.sh debug inspect`
> `./setup.sh debug login <commands>`


Nous pouvons aussi nous rendre sur ce site [Mail_tester](https://www.mail-tester.com/), envoyer un mail sur l'adresse qui sera afficher et quelques instant après, nous aurons toutes les informations. 
