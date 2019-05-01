Welcome to the yi-hack-v4 wiki!

### Proxy setting @2019/4/30
```
$ vi /home/yi-hack-v4/etc/proxychains.conf 
[ProxyList]
socks4 114.119.40.107 1080
socks4 182.61.178.242 1080
$ reboot
```

### Time zone setting
```
$ echo KST-9 > /etc/TZ
$ reboot
```