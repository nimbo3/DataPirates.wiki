## Install
Download the last stable version from [Link](http://apache.mirror.gtcomm.net/hbase/stable/)  
Extract And Move To /usr/local/hbase/

## Configs
### .bashrc
```
export HBASE_HOME=/usr/local/hbase
export PATH=$PATH:$HBASE_HOME/bin
```
Then `source ~/.bashrc`  
### hbase-env.sh
```
export JAVA_HOME="/usr/lib/jvm/jdk1.8.0_211"
```

### hbase-site.xml
```
<configuration>
   <property>
      <name>hbase.rootdir</name>
      <value>hdfs://localhost:8030/hbase</value>
   </property>
   
   <property>
     <name>hbase.cluster.distributed</name>
     <value>true</value>
   </property>
</configuration>
```

### regionservers
put ip's of all your slaves in this file

### Grant Access For Hadoop User
```
chown -R hadoop:hadoop /usr/local/hbase/
```

### Change SSH Default Port `hbase-env.sh`
```
export HBASE_SSH_OPTS="-p <num>"
```