Here you can find out how to install various files for a Debian based OS, including Ubuntu. I've only extensively tested on [Debian 12.4](https://www.debian.org/CD/netinst/) and [Ubuntu 23.10](https://ubuntu.com/download/server). Ubuntu seems to have a few minor issues not present in Debian, firstly the timezone isn't set during setup so you get UTC timezone, and when you do change the timezone, by doing dpkg-reconfigure tzdata, php seems stuck in UTC.

Before installing anything go to the [Sensibo.com API key](Getting-a-Sensibo.com-API-key) page and create a new API key.

### Install dependencies

```
sudo apt -y install sudo python3-mysqldb mariadb-server mariadb-client lighttpd php-cgi \
                    php-mysql python3-daemon python3-dateutil nano python3-systemd \
                    php-redis redis-server git
```

Next we need to enable PHP

```
sudo lighty-enable-mod fastcgi-php
sudo service lighttpd force-reload
```

### Adding a user to the system, so the daemon doesn't run as root

```
sudo useradd --home-dir /nonexistent --shell /bin/false sensibo
```

You now need to get the userid and groupid

```
sudo id -u sensibo
sudo id -g sensibo
```

### Configure MariaDB

```
wget -O schema.sql https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/schema.sql
nano schema.sql
```
Change the password in the schema.sql file, you will need to save this for configuring later. Once you have done this you can import the schema into MariaDB.

```
sudo mysql < schema.sql
```

### Installation of the config file

```
sudo wget -O /etc/sensibo.conf https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/sensibo.conf
sudo chmod 600 /etc/sensibo.conf
sudo chown root: /etc/sensibo.conf
sudo nano /etc/sensibo.conf
```

Make sure to update the database password and the API key from Sensibo.com. You will most likely need to change the userid and groupid to match the user account created.

### Install by Downloading Manually
#### Installation of the daemon

```
sudo wget -O /usr/bin/sensibo_daemon.py https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/bin/sensibo_daemon.py
sudo chmod 755 /usr/bin/sensibo_daemon.py
sudo chown root: /usr/bin/sensibo_daemon.py
```

#### Install the PHP files to display graphs

**Only do these steps if you aren't using the git install method.**

```
sudo mkdir -p /var/www/html/sensibo
sudo wget -O /var/www/html/sensibo/index.php https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/index.php
sudo wget -O /var/www/html/sensibo/data.php https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/data.php
sudo wget -O /var/www/html/sensibo/toggleAC.php https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/toggleAC.php
sudo wget -O /var/www/html/sensibo/graphs.php https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/graphs.php
sudo wget -O /var/www/html/sensibo/modes.php https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/modes.php
sudo wget -O /var/www/html/sensibo/getDefaultMode.php https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/getDefaultMode.php
```

```
sudo wget --no-clobber -O /var/www/html/sensibo/mariadb.php https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/mariadb.php-sample
sudo wget -O /var/www/html/sensibo/exit.png https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/exit.png
sudo wget -O /var/www/html/sensibo/on.png https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/on.png
sudo wget -O /var/www/html/sensibo/off.png https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/off.png
sudo wget -O /var/www/html/sensibo/settings.png https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/settings.png
sudo wget -O /var/www/html/sensibo/img_avatar2.png https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/img_avatar2.png
sudo wget -O /var/www/html/sensibo/left.png https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/left.png
sudo wget -O /var/www/html/sensibo/right.png https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/right.png
sudo wget -O /var/www/html/sensibo/wand.png https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/wand.png
sudo wget -O /var/www/html/sensibo/favicon.svg https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/favicon.svg
sudo wget -O /var/www/html/sensibo/canvasjs.min.js https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/web/canvasjs.min.js
sudo chmod 644 /var/www/html/sensibo/*.{php,png,svg,js}
sudo nano /var/www/html/sensibo/mariadb.php
```

You just need to enter the db password from above and the API key if you want to control your AC from the webpage, you should also change the admin and user passwords as well, otherwise people on the internet could turn your aircon on and off.

### Install by doing a git clone

```
sudo su -
cd /root
chmod 711 /root
git clone https://github.com/evilbunny2008/sensibo-python-sdk.git
ln -s /root/sensibo-python-sdk/bin/sensibo_daemon.py /usr/bin/sensibo_daemon.py
ln -s /root/sensibo-python-sdk/web /var/www/html/sensibo
cp -i /root/sensibo-python-sdk/web/mariadb.php-sample /root/sensibo-python-sdk/web/mariadb.php
nano /root/sensibo-python-sdk/web/mariadb.php
exit
```

You just need to enter the db password from above and the API key if you want to control your AC from the webpage, you should also change the admin and user passwords as well, otherwise people on the internet could turn your aircon on and off.

Then to keep updated you simply do the following:
```
sudo su -
cd /root/sensibo-python-sdk
git pull
systemctl restart sensibo_daemon
exit
```

### Installation of SystemD unit file

```
sudo wget -O /etc/systemd/system/sensibo_daemon.service https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/sensibo_daemon.service
sudo chmod 644 /etc/systemd/system/sensibo_daemon.service
sudo chown root: /etc/systemd/system/sensibo_daemon.service
sudo systemctl daemon-reload
sudo systemctl enable sensibo_daemon
sudo systemctl start sensibo_daemon
```

### Viewing the data

Now you can go to the IP of the system and view your graphs. To get the IP you can run "ip ro", below is example output:

```
# ip ro
default via 192.168.0.1 dev enp1s0 
192.168.0.0/24 dev enp1s0 proto kernel scope link src 192.168.0.10 
```
As you can see above, the IP is after link src and now go to http://192.168.0.10/sensibo/, and you should see graphs.