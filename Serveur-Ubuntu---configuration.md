> Installation et configuration du serveur Ubuntu 16.04

[Retourner à la liste des configurations des outils](https://github.com/pixelhumain/wiki/wiki/Configuration-des-outils-%C3%A0-usage-interne)

# Monter le 2ème disque dur dans /var/www
sudo nano /etc/fstab
```
LABEL=cloudimg-rootfs   /        ext4   defaults        0 0
# /home was on /dev/sda8 during installation
UUID=4a4004ff-9191-432c-8693-75dbf533f061    /var/www           xfs    defaults        0       2
bindfs#/var/www /home/web/www fuse force-user=web,force-group=web,create-for-user=www-data,create-for-group=www-data,create-with-perms=0755,chgrp-ignore,chown-ignore,chmod-ignore 0 0
```

# Firewall
en fin de https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04


# LAMP
https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04

```
sudo apt-get install php-bcmath php-bz2 php-ctype php-curl php-date php-dom php-enchant php-exif php-fileinfo php-ftp php-gd php-gettext php-iconv php-imagick php-imap php-intl php-json php-mbstring php-mcrypt php-memcache php-memcached php-mysql php-mysqli php-mysqlnd php-pgsql php-posix php-redis php-sockets php-sqlite3 php-tokenizer php-wddx php-xml php-xmlreader php-xmlrpc php-xmlwriter php-xsl php-zip
sudo nano /etc/apache2/apache2.conf
```

Rajouter à la fin du fichier : `ServerName 83.166.144.90`

`nano /etc/php/x.x/apache2/php.ini` :
```
post_max_size = 50M
upload_max_filesize = 50M
max_file_uploads = 50
```

## phpMyAdmin
https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-12-04 : utiliser le même mdp pour phpMyAdmin que pour MySQL

## PHP 5.6
https://phpraxis.wordpress.com/2016/05/16/install-php-5-6-or-5-5-in-ubuntu-16-04-lts-xenial-xerus/
```
sudo apt-get -y install php5.6-mysql php5.6-cli php5.6-curl php5.6-json php5.6-sqlite3 php5.6-mcrypt php5.6-curl php5.6-mcrypt php5.6-curl php5.6-gd php5.6-xml php5.6-xmlrpc php5.6-mbstring libapache2-mod-php5.6 php5.6-zip
```

# Email
https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-as-a-send-only-smtp-server-on-ubuntu-16-04

# FTP
http://blog.netgusto.com/solving-web-file-permissions-problem-once-and-for-all/
```
sudo su
adduser web
apt-get -y install bindfs
mkdir -p /home/web/www
chown web:web /home/web/www
chmod 755 /home/web/www
nano /etc/fstab
	bindfs#/var/www /home/web/www fuse force-user=web,force-group=web,create-for-user=www-data,create-for-group=www-data,create-with-perms=0755,chgrp-ignore,chown-ignore,chmod-ignore 0 0
mount /home/web/www
nano /etc/rc.local
	mount /home/web/www
```

https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-16-04
```
sudo su
apt-get update
apt-get install vsftpd
ufw allow 20/tcp
ufw allow 21/tcp
ufw allow 990/tcp
ufw allow 40000:50000/tcp
nano /etc/vsftpd.conf
```
décommmenter `write_enable=YES`et rajouter :
`pasv_min_port=40000`
`pasv_max_port=50000`

```
sudo /etc/init.d/vsftpd restart
sudo openssl req -new -x509 -days 365 -nodes -out /etc/ssl/private/vsftpd.cert.pem -keyout /etc/ssl/private/vsftpd.key.pem
```
mettre FR uniquement, le reste on valide direct
```
sudo chown root:root /etc/ssl/private/vsftpd.pem*
sudo nano /etc/vsftpd.conf
```
et mettre :
```
	rsa_cert_file=/etc/ssl/private/vsftpd.cert.pem
	rsa_private_key_file=/etc/ssl/private/vsftpd.key.pem
	ssl_enable=YES
		et rajouter :
	allow_anon_ssl=NO
	force_local_data_ssl=YES
	force_local_logins_ssl=YES
	ssl_tlsv1=YES
	ssl_sslv2=NO
	ssl_sslv3=NO
	require_ssl_reuse=NO
	ssl_ciphers=HIGH
```
Puis relancer le serveur :
```
sudo /etc/init.d/vsftpd restart
```

# DNS
https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-16-04
+ configurer le DNS sur Gandi dans « Fichier de zone » -> « Editer la zone »

## SSL pour HTTPS avec Letsencrypt
https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04
A la fin, on a créé un fichier /etc/apache2/sites-available/app.printemps-education.org-le-ssl.conf

# LDAP
> Non finalisé, à reprendre

Attention avant apt-get install phpldapadmin !
	Vérifier après que le serveur apache marche encore, sinon faut faire une apt-get remove --purge apache2 puis réinstaller, rajouter les modules qui manquent a2enmod et voir la liste ls /etc/apache2/mods-available/ , rajouter les sites-availables, reconfigurer les HTTPS

Attention : il semblerai qu'à l'install, il faut choisir un sous domaine pour ne pas être en interaction avec un autre site, mais j'en suis pas sûr
D'abord créer le sous domaine sous apache a2ensite ldap.make.social.conf et le rendre en HTTPS : certbot --apache -d ldap.make.social

https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-openldap-and-phpldapadmin-on-ubuntu-16-04
Si apache marche plus après l'install : https://support.plesk.com/hc/en-us/articles/213946305-Apache-crashes-on-reload-and-websites-show-502-Bad-Gateway-seg-fault-or-similar-nasty-error-detected-in-the-parent-process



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