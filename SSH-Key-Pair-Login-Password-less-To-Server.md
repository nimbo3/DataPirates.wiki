1. Before generating a new SSH key pair first, check for existing SSH keys on your Ubuntu client machine.
```
ls -l ~/.ssh/id_*.pub
```
If there are existing keys, you can either use those and skip the next step or backup up the old keys and generate new ones.
```
ssh-keygen -t rsa -b 4096 -C "your_email@domain.com"
//edited by AlirezaAsadi2018(do the following too):
cat /home/{your_user}/.ssh/id_rsa.pub >> .ssh/authorized_keys
```
* -t rsa : public-key cryptosystems
* -b 4096 : 4096 bits SSH key pair
* -C "comment" : custom comment (prefer : email)

Enter to save key in default folder or write a directory and enter.
Enter optional passphrase .

2. To verify your new SSH key pair is generated, type:
```
ls ~/.ssh/id_*
```

3. The easiest and the recommended way to copy your public key to the server is to use a utility called ssh-copy-id
```
ssh-copy-id remote_username@server_ip_address -p port
```
and then enter server password

4. login to server using ssh keys
```
ssh remote_username@server_ip_address
```
5. To check the public key added to server, go to 
```
/.ssh/authorized_keys
```