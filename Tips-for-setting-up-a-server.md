If you're running your own natlas server and you're running elasticsearch on the same node, make sure that elasticsearch is running before the natlas-server service launches, otherwise it'll only display 0 results. This is particularly important after a system reboot, because the natlas-server depends only on network before it starts, and starts significantly faster than elasticsearch does. You might be able to fix it locally by having your systemd unit depend on the elasticsearch unit.


## Debugging SMTP Server
If you find yourself in need of debugging the mail-related functions, it can be helpful to use python's smtpd to stand up a debugging server instead of waiting for emails to be delivered to the appropriate inbox.
```
sudo python -m smtpd -n -c DebuggingServer localhost:25
```