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
### Check default configuration
Please note that all the incoming connections will be denied by default while the outgoing connections will be allowed. To check the default configuration, you can use the following command:
```
sudo ufw show raw
```
### Allow connections to SSH
```
sudo ufw allow ssh
```
or
```
sudo ufw allow 22/tcp
```

### Enable / Disable / Reload
```
sudo ufw enable
sudo ufw disable
sudo ufw realod
```

### List all the profiles provided by installed packages:
```
ufw app list
```
Allow app by name :
```
ufw allow "Apache Full"
```
Allow by Port And Connection type:
```
sudo ufw allow 80/tcp
sudo ufw delete allow 443
```
See the full status of UFW :
```
ufw status verbose
```

allow ip and port 
```
ufw allow from ip to any port port
```
