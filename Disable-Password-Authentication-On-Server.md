1. Set PasswordAuthentication attr in `/etc/ssh/sshd_config` To No
```bash
PasswordAuthentication no
```
And make sure these attributes are set like this :
```
RSAAuthentication yes
PubkeyAuthentication yes
ChallengeResponseAuthentication no
```
2. Type this to reload the SSH daemon:
```bash
sudo systemctl reload sshd
```