To uninstall and clean things up you can do the following:

### Remove sensibo_daemon and associated files

```
sudo systemctl stop sensibo_daemon
sudo rm /etc/sensibo.conf /etc/systemd/system/sensibo_daemon.service /var/www/html/index.php \
        /var/www/html/mariadb.php /var/www/html/toggleAC.php /usr/bin/sensibo_daemon.py schema.sql \
        /var/www/html/data.php
sudo systemctl daemon-reload
```

### Remove installed packages

```
sudo apt purge mariadb-server mariadb-client mariadb-client-core libmariadb3 mariadb-common \
               mariadb-server-core python3-mysqldb lighttpd php-cgi php-mysql python3-daemon \
               python3-dateutil nano php-curl
```

### Remove dependcies no longer needed

```
sudo apt autoremove
```

```
sudo dpkg --purge php-common php8.2-cgi php8.2-cli php8.2-common php8.2-mysql php8.2-opcache \
                  php8.2-readline libmagic1 rsync 
```

### Remove the user account

```
sudo userdel -r sensibo
```

### Your system should be clean now

and now you should have a clean system