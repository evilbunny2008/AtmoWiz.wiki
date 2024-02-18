If you come across a bug or display issue there is a number of things you can try to debug them before reaching out for help.

### Incorrect date(s) and/or time(s) being displayed

I noticed when installing [Ubuntu Server 23.10](https://ubuntu.com/download/server), the timezone isn't being set and instead you get UTC dates and times. You can fix that on recent [Debian](https://www.debian.org) based systems by running the following commands and following on screen prompts:

```
dpkg-reconfigure tzdata
```

On other systems, and older Debian based systems you may need to run:
```
tzconfig
```

### Browser Errors

If the graphs aren't displaying, or not displaying properly you should hit F12 in the browser and then click on the console tab and check for log and error messages.

### PHP Errors

You can check for PHP errors by doing the following:
```
tail -f /var/log/lighttpd/error.log
```

### Errors logged to Journald

You can check the journal logs since last boot for the sensibo_daemon.py by doing the following:
```
journalctl -b -u sensibo_daemon
```
If you want to keep watching for fresh info in journald you can do the following:
```
journalctl -f -u sensibo_daemon
```

For further reading on journald and the journalctl commands check out [this article on it](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs#basic-log-viewing) or [this write-up](https://github.com/weewx/weewx/wiki/view-logs#journalctl) by the folks at [weeWX](https://weewx.com)

### Last Resort

If all else fails you can always try rebooting