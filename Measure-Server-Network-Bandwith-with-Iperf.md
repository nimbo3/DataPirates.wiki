### just type the below command in terminal :)
```
ethtool eth0 | grep -i speed
```





### One both machines run:
```
sudo apt-get install iperf
```
We'll start an iperf server on one of the machines:
```
iperf -s
```
And then on the other computer, tell iperf to connect as a client:
```
iperf -c <address of other computer>
```
On the client machine, you'll see something like this:
```
------------------------------------------------------------
Client connecting to tim, TCP port 5001
TCP window size: 16.0 KByte (default)
------------------------------------------------------------
[  3] local 192.168.0.4 port 37248 connected with 192.168.0.5 port 5001
[ ID] Interval       Transfer     Bandwidth
[  3]  0.0-10.0 sec  1.04 GBytes    893 Mbits/sec
```
Of course, if you're running a firewall on the server machine, you'll need to allow connections on port 5001 or change the port with the -p flag.

* Use `-u` for start Client And Server for UDP rather than TCP
* seconds to transmit  (default 10 secs) : `-t 30`