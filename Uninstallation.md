To uninstall and clean things up you can do the following:

```
sudo rm /etc/sensibo.conf /etc/systemd/system/sensibo_daemon.service \
        /var/www/html/index.php /var/www/html/mariadb.php /usr/bin/sensibo_daemon.py schema.sql
sudo systemctl daemon-reload
```

```
sudo apt purge mariadb-server mariadb-client mariadb-client-core libmariadb3 \
               mariadb-common mariadb-server-core python3-mysqldb lighttpd \
               php-cgi php-mysql python3-daemon python3-dateutil nano
```

```
sudo apt autoremove
```

```
sudo dpkg --purge php-common php8.2-cgi php8.2-cli php8.2-common php8.2-mysql \
                  php8.2-opcache php8.2-readline libmagic1 rsync 
```

and now you should have a clean system