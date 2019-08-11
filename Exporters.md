## Kafka

[Download Link](https://github.com/danielqsj/kafka_exporter)
```
./kafka_exporter --kafka.server=slave1:9092 --kafka.server=slave2:9092 --kafka.server=slave3:9092
```  
  
## Zookeeper
[Download Link](https://github.com/lucianjon/zk-exporter)
```
zk-exporter -port 9150 -servers slave1:2181,slave2:2181,slave3:2181 -pollinterval 30s
```