To uninstall and clean things up you can do the following:

### Remove the AtmoWiz Daemon and associated files

```
sudo systemctl stop atmowiz.service
sudo rm -f /etc/atmowiz.conf /etc/systemd/system/atmowiz.service schema.sql /usr/bin/atmowiz.py
sudo rm -rf /var/www/html/atmowiz
sudo systemctl daemon-reload
```

### Remove installed packages

```
sudo apt purge mariadb-server mariadb-client mariadb-client-core libmariadb3 mariadb-common \
               mariadb-server-core python3-mysqldb lighttpd php-cgi php-mysql python3-daemon \
               python3-dateutil nano python3-systemd php-redis redis-server git php-intl \
               python3-setproctitle
```

### Remove dependencies no longer needed

```
sudo apt autoremove
```

```
sudo dpkg --purge php-common php8.2-cgi php8.2-cli php8.2-common php8.2-mysql php8.2-opcache \
                  php8.2-readline libmagic1 rsync 
```

### Remove the user account

```
sudo userdel -r atmowiz
```

### Your system should be clean now

and now you should have a clean system