# Welcome to the sensibo-python-sdk wiki!

Here you can find out how to install various files and set things in motion on reboot.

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

