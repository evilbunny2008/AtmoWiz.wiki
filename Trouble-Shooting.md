If you come across a bug or display issue there is a number of things you can try to find out.

### Browser Errors

Firstly hit F12 in the browser and then click on the console tab and check for error messages.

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

### Last Resort

If all else fails you can always try rebooting