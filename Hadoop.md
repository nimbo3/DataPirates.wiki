### Change DNS Servers To Config Without Ip
append this to /etc/hosts
```
server-ip name
```

### Create User For Hadoop
```
adduser hadoop
usermod -aG sudo hadoop
```

### Download
[releases](http://hadoop.apache.org/releases.html)
Download With `wget` and extract with `tar xvf`  
then `mv folder /usr/local/hadoop`  
then with chown grant access to hadoop folder for hadoop user :
```
chown -R hadoop:hadoop /usr/local/hadoop
```
**very important: From now on change user to hadoop with `su hadoop`**
### In .bashrc :
change `/usr/lib/jvm/jdk1.8.0_211` to Your Java Home Directory
```
export J2SDKDIR="/usr/lib/jvm/jdk1.8.0_211"
export J2REDIR="/usr/lib/jvm/jdk1.8.0_211/jre"
export JAVA_HOME="/usr/lib/jvm/jdk1.8.0_211"
export DERBY_HOME="/usr/lib/jvm/jdk1.8.0_211/db"
export HADOOP_HOME="/usr/local/hadoop"
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export HADOOP_YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export HADOOP_OPTS="-Djava.library.path=$HADOOP_INSTALL/lib"
export PATH=$PATH:$JAVA_HOME/bin:$JAVA_HOME/db/bin:$JAVA_HOME/jre/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

### In /usr/local/hadoop/etc/hadoop/hadoop-env.sh
```
export JAVA_HOME="/usr/lib/jvm/jdk1.8.0_211"
export HDFS_NAMENODE_USER="hadoop"
export HDFS_DATANODE_USER="hadoop"
export HDFS_SECONDARYNAMENODE_USER="hadoop"
export YARN_RESOURCEMANAGER_USER="hadoop"
export YARN_NODEMANAGER_USER="hadoop"
```
 **WARNING:You must source .bashrc and hadoop-env.sh after changing them**
## Initial Configuration for Each Node
### In `core-site.xml`
```
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://master:9000</value>
    </property>
</configuration>
```

### In `hdfs-site.xml`
```
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>2</value>
        </property>
        <property>
                <name>dfs.namenode.name.dir</name>
                <value>file:///usr/local/hadoop/hdfs/data</value>
        </property>
        <property>
                <name>dfs.permission</name>
                <value>false</value>
        </property>
</configuration>
```

### In `mapred-site.xml`
```
<configuration>
    <property>
        <name>mapreduce.jobtracker.address</name>
        <value>master:54311</value>
    </property>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
</configuration>
```

### In `yarn-site.xml`
```
<configuration>

    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
    <property>
        <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
        <value>org.apache.hadoop.mapred.ShuffleHandler</value>
    </property>
    <property>
        <name>yarn.resourcemanager.hostname</name>
        <value>master</value>
    </property>
</configuration>
```

### Format HDFS Data 
```
hadoop namenode -format
```
If you are using a firewall, you’ll need to open port 9000.

### Set Up SSH for Each Node ((LATER))
##  Configure the Master Node ((LATER))

##  Configure the Worker Nodes
### In `etc/hadoop/hdfs-site.xml`
```

<configuration>
    <property>
        <name>dfs.replication</name>
        <value>2</value>
    </property>
    <property>
        <name>dfs.data.dir</name>
        <value>file:///usr/local/hadoop/hdfs/data</value>
    </property>
</configuration>
```


On hadoop-master, you should set up the ssh configuration to include each of the hostnames of the related nodes. Open the configuration file for editing, using nano:

nano ~/.ssh/config
You should modify the file to look like the following, with relevant IPs and usernames added.
```
Host hadoop-master-server-ip
    HostName hadoop-example-node-server-ip
    User sammy
    IdentityFile ~/.ssh/id_rsa

Host hadoop-worker-01-server-ip
    HostName hadoop-worker-01-server-ip
    User sammy
    IdentityFile ~/.ssh/id_rsa

Host hadoop-worker-02-server-ip
    HostName hadoop-worker-02-server-ip
    User sammy
    IdentityFile ~/.ssh/id_rsa

Host hadoop-worker-03-server-ip
    HostName hadoop-worker-03-server-ip
    User sammy
    IdentityFile ~/.ssh/id_rsa
```


### Set ssh port for Hadoop And Hbase

In hadoop-env.sh there is the HADOOP_SSH_OPTS environment variable. I'm not really sure what it does, but you are welcome to try and set a port like so.
```
export HADOOP_SSH_OPTS="-p <num>"
```
Also not sure about this one, but in hbase-env.sh
```
export HBASE_SSH_OPTS="-p <num>"
```
Once done setting all the configs, restart the Hadoop services
```
stop-all.sh
start-all.sh
```


[first and the best](https://www.digitalocean.com/community/tutorials/how-to-spin-up-a-hadoop-cluster-with-digitalocean-droplets)

https://www.digitalocean.com/community/tutorials/how-to-install-hadoop-in-stand-alone-mode-on-ubuntu-16-04

https://www.tutorialspoint.com/hadoop/hadoop_enviornment_setup.htm

https://linuxconfig.org/how-to-install-hadoop-on-ubuntu-18-04-bionic-beaver-linux

[hadoop bundled dependencies]( https://cwiki.apache.org/confluence/display/HADOOP/Bundled+dependencies)

[toread fully distributed](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/ClusterSetup.html)

[toread psudo distri mode](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html)