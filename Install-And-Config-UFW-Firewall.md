### Installation
```
sudo apt-get install ufw
```
check that install was successful and get status of ufw :
```
sudo ufw status
```
### Using IPv6 with UFW (Optional)
To check if IPv6 is disabled through sysctl :
```bash
sysctl -a|grep disable_ipv6
```
output :
```bash
disable_ipv6 = 0
```

then go to `/etc/default/ufw` and change it to :
```
IPV6=yes
```