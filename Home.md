Welcome to the yi-hack-v4 wiki!

### Proxy setting @2019/4/30
```
$ vi /home/yi-hack-v4/etc/proxychains.conf
random_chain

chain_len = 1

tcp_read_time_out 15000
tcp_connect_time_out 8000

[ProxyList]
socks4 114.119.40.107 1080
socks4 182.61.178.242 1080
$ reboot
```

### Fix CloudAPI script (https://github.com/TheCrypt0/yi-hack-v4/issues/37)
```
$ vi /home/app/CloudAPI
#!/bin/sh

CONF_FILE="etc/system.conf"

if [ -d "/usr/yi-hack-v4" ]; then
        YI_HACK_V4_PREFIX="/usr/yi-hack-v4"
elif [ -d "/home/yi-hack-v4" ]; then
        YI_HACK_V4_PREFIX="/home/yi-hack-v4"

get_config()
{
	key=$1
	grep $1 $YI_HACK_V4_PREFIX/$CONF_FILE | cut -d "=" -f2
}

# Log parameters forwared to cloudAPI_real
echo "$@" >> /tmp/cloudAPI_real_parameters.log
                
if [ "$4" == "https://api.xiaoyi.com/v4/ipc/check_did" ]; then
	echo '{"allow":true,"code":"20000"}'
elif [[ $(get_config PROXYCHAINSNG) == "yes" ]] ; then
	$YI_HACK_V4_PREFIX/bin/proxychains4 ./cloudAPI_real "$@"
else
	./cloudAPI_real "$@"
fi
```