Welcome to the dp-techno-quest wiki!
# setup

## setup environment

add user

```
sudo adduser kasai
sudo useradd -a -G sudo adm dialout kasai
```

change to use jp mirrors in apt.

```
sudo sed -i -e "s/mirrors.sohu.com/jp.archive.ubuntu/g" /etc/apt/sources.list
sudo apt update 
```

install sshd

```
sudo apt install openssh-server
```

change priority of network route.
make priority of wlan0 higher than other route.

### tentative

```
sudo route add -net default gw 192.168.1.1 netmask 0.0.0.0 dev wlan0 metric 10
```

### permanent

```
sudo vi /etc/network/if-up.d/static-routes
```

```
#!/bin/sh

/sbin/route add -net default gw 192.168.1.1 netmask 0.0.0.0 dev wlan0 metric 10 
```

```
sudo chmod +x /etc/network/if-up.d/static-routes
```