1) First Install a JDK if needed : Oracle JDK (suggested)  
2) Install maven, libssl-dev, build-essential, pkgconf, and cmake, all with `apt install`  
* C compiler (e.g. GNU C Compiler)
GNU Autools Chain: autoconf, automake, libtool
zlib-development package (stable version >= 1.2.0)
openssl-development package(e.g. libssl-dev)

3) Install the library protobuf:  
```
sudo apt install autoconf automake libtool curl make g++ unzip
wget https://github.com/protocolbuffers/protobuf/releases/download/v3.6.1/protobuf-all-3.6.1.tar.gz
tar xzf protobuf-all-3.6.1.tar.gz
cd protobuf-3.6.1/
./configure
make
make check
sudo make install
sudo ldconfig # refresh shared library cache.
```
now check if protobuf works:
```
$ protoc --version
answer is : libprotoc 3.6.1
```
4) download hadoop sources:  
```
wget https://www-us.apache.org/dist/hadoop/common/hadoop-2.7.7/hadoop-2.7.7-src.tar.gz
tar xvf hadoop-2.7.7-src.tar.gz
cd hadoop-2.7.7-src
```
5) compile sources with maven:  
```
mvn package -Pdist,native -DskipTests -Dtar
```
finally copy libraries to your hadoop directory:
```
cd hadoop-dist/target/hadoop-2.7.7/
 
```
6) copy lib folder to your `$HADOOP_HOME`  

7) add these to your `$HADOOP_HOME/etc/hadoop/hadoop-env.sh` file:
```
nano $HADOOP_HOME/etc/hadoop/hadoop-env.sh
export HADOOP_COMMON_LIB_NATIVE_DIR=${HADOOP_HOME}/lib/native
export HADOOP_OPTS="-Djava.library.path=${HADOOP_HOME}/lib/native/"
```
8) do the following for hbase:
```
cd /usr/local/hbase
mkdir -p lib/native
ln -s $HADOOP_HOME/lib/native lib/native/Linux-amd64-64
```
