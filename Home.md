# Welcome to the sensibo-python-sdk wiki!

Here you can find out how to install various files for a Debian based OS, including Ubuntu.

This is a fork of [Sensibo Python SDK](https://github.com/Sensibo/sensibo-python-sdk)

### Install dependencies

```
apt install sudo python3-pymysql mariadb-server 
```

### Installation of the config file

```
sudo wget -O /etc/sensibo.conf https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/sensibo.conf
sudo chmod 600 /etc/sensibo.conf
sudo chown root: /etc/sensibo.conf
```

### Installation of the daemon

```
sudo wget -O /usr/bin/sensibo_daemon.py https://github.com/evilbunny2008/sensibo-python-sdk/raw/master/sensibo_daemon.py
sudo chmod 755 /usr/bin/sensibo_daemon.py
sudo chown root: /usr/bin/sensibo_daemon.py
```

