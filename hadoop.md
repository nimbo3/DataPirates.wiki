### In .bashrc :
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
export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::") or the simple directory is enough
export HDFS_NAMENODE_USER="hadoop"
export HDFS_DATANODE_USER="hadoop"
export HDFS_SECONDARYNAMENODE_USER="hadoop"
export YARN_RESOURCEMANAGER_USER="hadoop"
export YARN_NODEMANAGER_USER="hadoop"
```
**  WARNING:You must source .bashrc and hadoop-env.sh after changing them**





https://www.digitalocean.com/community/tutorials/how-to-install-hadoop-in-stand-alone-mode-on-ubuntu-16-04

https://www.tutorialspoint.com/hadoop/hadoop_enviornment_setup.htm

https://linuxconfig.org/how-to-install-hadoop-on-ubuntu-18-04-bionic-beaver-linux

[hadoop bundled dependencies]( https://cwiki.apache.org/confluence/display/HADOOP/Bundled+dependencies)

[toread fully distributed](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/ClusterSetup.html)

[toread psudo distri mode](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html)