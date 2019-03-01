The T-Pot WebUI is reachable via <ip>:64297 and is served by a docker container running NGINX.

To add a new user just follow these steps:
```
sudo su -
systemctl stop tpot
htpasswd /data/nginx/conf/nginxpasswd <username>
> New password:
> Re-type new password:
> Adding password for user foobar
systemctl start tpot
```

If you want to remove users you just modify `nginxpasswd` with `vi` or any other editor and restart T-Pot again.