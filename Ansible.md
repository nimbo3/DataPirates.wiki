## Install
```
sudo apt update
sudo apt install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```

## Run Playbook
```
ansible-playbook crawler-deploy-playbook.yml -i inventory -v
```
-v : verbose mode  
-i : inventory location  