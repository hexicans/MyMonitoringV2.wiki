Monitorez vos systèmes grâce à MyMonitor! Panel de monitoring par test de connexion. Gratuit et Open Source, facilement intégrable à votre projet, il vous permettra de surveiller en temps réel votre infrastructure (serveurs, sites, services,...)

Installation : Il faut importer le fichier admin.sql dans votre base de donnée. Ensuite, dans le fichier config.php, il faut renseigner vos identifiants sql. Il est conseillé de supprimer ce compte et d'en créer un, avec votre adresse mail, pour recevoir les alertes.

Pour la cron, il faut la mettre toute les une minutes. Elle permet de détecter les serveurs online/offline et d'envoyer une notification si c'est offline. Le fichier pôur la crontab est crontab.php

*/1 * * * * php [votrechemin]/cron.php