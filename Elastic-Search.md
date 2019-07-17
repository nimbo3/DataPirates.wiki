## Import the Elasticsearch PGP Key

Download and install the public signing key:

`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -`

## Installing from the APT repository

You may need to install the apt-transport-https package on Debian before proceeding:

`sudo apt-get install apt-transport-https`

Save the repository definition to /etc/apt/sources.list.d/elastic-7.x.list:

`echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list`

## Install

`sudo apt-get update && sudo apt-get install elasticsearch`

## Run

`sudo apt-get update && sudo apt-get install elasticsearch`

Run

`sudo apt-get update && sudo apt-get install elasticsearch`

## Useful links
https://www.elastic.co/guide/en/elasticsearch/reference/7.2/deb.html#deb-repo
https://www.elastic.co/guide/en/elasticsearch/reference/7.x/modules-discovery-bootstrap-cluster.html