### Prerequisites
to follow along, you will need: 
* Java installed on your system (preferably Java 8)
* zookeeper cluster running on servers

### Download Kafka
you can download Kafka [here](https://kafka.apache.org/downloads) for each server (download the binary ones)
```
wget https://www-us.apache.org/dist/kafka/2.3.0/kafka_2.11-2.3.0.tgz
tar -xzf kafka_2.11-2.3.0.tgz
mv kafka_2.11-2.3.0/ /usr/local/kafka
```

### Configuration
go inside extracted kafka folder
add or change below configuration in `config/server.properties` on each server:
```
# The id of the broker. This must be set to a unique integer for each broker.
broker.id=<id> 
 
# "somehow optional" A comma seperated list of directories under which to store log files
log.dirs=/tmp/kafka-logs

# add all 3 zookeeper instances ip here
zookeeper.connect=<ip>:2181,<ip>:2181,<ip>:2181
```
and also add or uncomment below configuration if needed in `config/server.properties` on each instance:
```
advertised.listeners = PLAINTEXT://<my.public.ip>:9092 
listeners = PLAINTEXT://0.0.0.0:9092

# current node public IP or hostname
# maybe not necessary its deprecated don't use it: advertised.host.name=hostname
```
Please check if hostname & advertised.host.name are same.

### Start servers
Save the config files.
Now it’s time to start Kafka on each instance.
Repeat this command on each server after switching to the Kafka server folder.
```
bin/kafka-server-start.sh -daemon ../config/server.properties
```

### Testing the setup
In order to test the setup, you can do the following:
On the first machine, produce some messages on the test topic. You can use this command.
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
```
```
bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
> <here you can type messages>
```
List of topics
```
bin/kafka-topics.sh --list --zookeeper localhost:2181
```
On the second machine, consume those messages.
```
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
```
You should be receiving the messages you have typed in the producer command.
bin/kafka-server-stop.sh 
Stop kafka on each node:
```
bin/kafka-server-stop.sh 
```

### Some links
[how-to-setup-zookeeper-cluster-for-kafka](https://codeforgeek.com/how-to-setup-zookeeper-cluster-for-kafka/)

[how-to-setup-multi-node-multi-broker-kafka-cluster-in-aws](https://codeforgeek.com/how-to-setup-multi-node-multi-broker-kafka-cluster-in-aws/)

[kafka-zookeeper-multi-node-cluster-setup](https://www.agiratech.com/kafka-zookeeper-multi-node-cluster-setup/)

[leader-not-available-kafka-in-console-producer](https://stackoverflow.com/questions/35788697/leader-not-available-kafka-in-console-producer)

Tip: to automate starting kafka we need to use systemd and services (these concepts are briefly explained in the following link)

[how-to-install-apache-kafka-on-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-install-apache-kafka-on-ubuntu-18-04)


```
bin/kafka-topics.sh --zookeeper localhost:2181 --delete --topic links
bin/kafka-topics.sh --zookeeper localhost:2181 --describe

bin/kafka-consumer-groups.sh --bootstrap-server slave1:9092  --describe --group tester

bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group link-consumer --topic links --reset-offsets --to-offset 57000000 --execute

kafka-consumer-groups --bootstrap-server <kafkahost:port> --group <group_id> --topic <topic_name> --reset-offsets --to-earliest --execute
[source](https://gist.github.com/marwei/cd40657c481f94ebe273ecc16601674b)
```



### Exporter
[Donwload](https://github.com/danielqsj/kafka_exporter/releases)