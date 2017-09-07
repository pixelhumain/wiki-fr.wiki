> Install et config des sauvegardes

# Sauvegardes locales

## HackMd

Noter l'ID du conteneur postgress :
```
sudo docker ps -a
```

Créer un script de sauvegarde dans le fichier  `/var/www/backups/scripts/hackmd.sh` :

```batchfile

#!/bin/sh
DATE=`date +"%Y-%m-%d_%H-%M-%S"`
docker exec 80c6a4ef581a pg_dump hackmd -U postgres > /var/www/backups/hackmd/$DATE.sql
find /var/www/backups/hackmd/* -mtime +30 -exec rm {} \;

if find /var/www/backups/hackmd/$DATE.sql -type f -size +10c 2>/dev/null | grep -q .; then
    echo "The backup has run successfully"
else
    echo "The backup has was unsuccessful"
    echo "La sauvegarde de HackMd a echoue. C est probablement l identifiant du conteneur posgress du docker qui a change" | mail -s "Probleme de sauvegarde sur le serveur Infomaniak" contact@marc.fun
fi
```

Puis programmer des sauvegardes journalières de la BDD :
```
sudo crontab -e
```
et rajouter :
```
@daily /var/www/backups/scripts/hackmd.sh
```

## Owncloud et les autres applis PHP/MySQL

```
su web
cd /home/web/www/backups
git clone https://gitlab.com/funkycram/files-and-sql-backup.git
cd files-and-sql-backup/configs
cp example.inc.php all.inc.php
```

Editer le fichier `all.inc.php` et mettre les valeurs suivantes :
```
	$dirListToSave = array(
		'/var/www/cloud.communecter.org/data',
		'/var/www/humhub.make.social/public_html/uploads',
	);
	$mysqlSaveDir = '/var/www/backups/all/MySql_Backups';
	$zipSaveDir = '/var/www/backups/all/Zip_Backups';
	$fileNamePrefix = 'backup_all_'.date('Y-m-d_H-i-s');
	
	$mysql_server = "localhost";
	$mysql_login = "root";
	$mysql_passwd = "co&Q@d45a%5d*n,52q";
	$mysql_bdd = "--all-databases"; // Si "--all-databases" : sauvegardera toutes les bases pour lesquelles pastel_mysqldump est autorisé

	$deleteBackupAfterDays = 15; // All backups older than xxx days will be removed
```

`sudo crontab -e` :
```
5 3  * *  * php /var/www/backups/files-and-sql-backup/backup.php config=all.inc.php
```

# Sauvegardes sur le serveur cloud Hubic

1. Créer un compte sur [Hubic](https://hubic.com) (nous utilisons le compte contact@openappecosystem.cc)
1. Créer un dossier "backups"

Sur le serveur, en tant qu'utilisateur root :
1. [Installer rclone](https://rclone.org/install/)
1. [Configurer rclone pour Hubic](https://rclone.org/hubic/)
1. `crontab -e` :
```
5 5  * *  * rclone --checkers=1 sync /var/www/backups remote:default/backups
```

Article intéressant si on voulait crypter les sauvegardes : http://nogues.pro/blog/backup-hubic-duplicity-rsync.html