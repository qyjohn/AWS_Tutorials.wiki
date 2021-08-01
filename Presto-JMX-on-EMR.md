### Introduction

The Java Management Extensions (JMX) framework was introduced in Java 1.5. It provides a way to observe what happens in the JVM, either running locally or on a remote computer. We recommend you to read [
Trail: Java Management Extensions (JMX)](https://docs.oracle.com/javase/tutorial/jmx/index.html) in [The Java Tutorial](https://docs.oracle.com/javase/tutorial/) to understand how JMX works.

Presto offers a [JMX Connector](https://prestodb.io/docs/current/connector/jmx.html), allowing observation on Presto via JMX. 

### Environment Setup

Launch an EMR cluster with PrestoSQL. SSH into the master node. Edit/Create Presto configuration file **/etc/presto/conf/catalog/jmx.properties**, with the following content:

~~~~
connector.name=jmx
jmx.dump-tables=java.lang:type=Runtime,com.facebook.presto.execution.scheduler:name=NodeScheduler
jmx.dump-period=10s
jmx.max-entries=86400
~~~~

Restart Presto:

~~~~
sudo systemctl restart presto-server
~~~~

Take a quick look at the JMX tables in Presto:

~~~~
[hadoop@ip-172-31-78-131 catalog]$ presto-cli 
presto> USE jmx.current;
USE

presto:current> SHOW TABLES;
                                                               Table                                                               
-----------------------------------------------------------------------------------------------------------------------------------
 com.sun.management:type=diagnosticcommand                                                                                         
 com.sun.management:type=hotspotdiagnostic                                                                                         
... ...
 presto.type:name=typeoperatorscache                                                                                               
 sun.nio.ch:context=http_1_1_h2c@20d3fff4,id=0,type=serversocketchannelimpl                                                        
(275 rows)

Query 20210801_221858_00003_y89gw, FINISHED, 3 nodes
Splits: 36 total, 36 done (100.00%)
0.27 [275 rows, 23.9KB] [1.02K rows/s, 88.7KB/s]

presto:current> DESC "presto.execution:name=queryexecution"; 
              Column               |  Type   | Extra | Comment 
-----------------------------------+---------+-------+---------
 executor.activecount              | bigint  |       |         
 executor.allowcorethreadtimeout   | boolean |       |         
 executor.completedtaskcount       | bigint  |       |         
 executor.corepoolsize             | bigint  |       |         
 executor.keepalivetime            | varchar |       |         
 executor.largestpoolsize          | bigint  |       |         
 executor.maximumpoolsize          | bigint  |       |         
 executor.poolsize                 | bigint  |       |         
 executor.queuedtaskcount          | bigint  |       |         
 executor.rejectedexecutionhandler | varchar |       |         
 executor.shutdown                 | boolean |       |         
 executor.taskcount                | bigint  |       |         
 executor.terminated               | boolean |       |         
 executor.terminating              | boolean |       |         
 node                              | varchar |       |         
 object_name                       | varchar |       |         
(16 rows)

Query 20210801_222349_00004_y89gw, FINISHED, 3 nodes
Splits: 36 total, 36 done (100.00%)
0.42 [16 rows, 1.71KB] [38 rows/s, 4.07KB/s]

presto:current> DESC "presto.execution:name=querymanager";
                      Column                       |  Type   | Extra | Comment 
---------------------------------------------------+---------+-------+---------
 abandonedqueries.fifteenminute.count              | double  |       |         
 abandonedqueries.fifteenminute.rate               | double  |       |         
... ...
 wallinputbytesrate.oneminute.percentiles          | varchar |       |         
 wallinputbytesrate.oneminute.total                | double  |       |         
 node                                              | varchar |       |         
 object_name                                       | varchar |       |         
(303 rows)

Query 20210801_222653_00007_y89gw, FINISHED, 3 nodes
Splits: 36 total, 36 done (100.00%)
0.25 [303 rows, 34.7KB] [1.19K rows/s, 137KB/s]

presto:current> SELECT queuedqueries FROM "presto.execution:name=querymanager";
 queuedqueries 
---------------
             0 
(1 row)

Query 20210801_222905_00008_y89gw, FINISHED, 2 nodes
Splits: 17 total, 17 done (100.00%)
0.24 [1 rows, 8B] [4 rows/s, 33B/s]

presto:current> exit
~~~~
 

### JMX Term

[JMX Term](https://docs.cyclopsgroup.org/jmxterm) is an open source command line based interactive JMX client written in Java. It lets user access a Java MBean server in command line console without graphical environment.

  