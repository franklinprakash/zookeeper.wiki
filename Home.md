ZOOKEEPER 
=========

=> Download the latest stable version of zookeeper.
(http://www.carfab.com/apachesoftware/zookeeper/)
=> Extract and keep it in particular folder.

Configuration (Multi server - Ensemble mode)
============================================
=> Copy conf/zoo_sample.cfg to conf/zoo.cfg

# The number of milliseconds of each tick
tickTime=2000
# The number of ticks that the initial
# synchronization phase can take
initLimit=10
# The number of ticks that can pass between
# sending a request and getting an acknowledgement
syncLimit=10
# the directory where the snapshot is stored.
# do not use /tmp for storage, /tmp here is just
# example sakes.
dataDir=/tmp/zookeeper
logDir=/home/maples/installs/zookeeper/log
# the port at which the clients will connect
clientPort=2181

server.1=prakash-java:2881:3881
server.2=vkarthik:2881:3881
server.3=maples-OptiPlex-790:2881:3881
server.4=maples-OptiPlex-9020:2881:3881
server.5=slave-3:2881:3881

# the maximum number of client connections.
# increase this if you need to handle more clients
maxClientCnxns=60
#
# Be sure to read the maintenance section of the
# administrator guide before turning on autopurge.
#
# http://zookeeper.apache.org/doc/current/zookeeperAdmin.html#sc_maintenance
#
# The number of snapshots to retain in dataDir
#autopurge.snapRetainCount=3
# Purge task interval in hours
# Set to "0" to disable auto purge feature
#autopurge.purgeInterval=1

=> ./bin/zkServer.sh status conf/zoo.cfg {status, start, stop}

=> ./bin/zkCli.sh -server localhost:2181
