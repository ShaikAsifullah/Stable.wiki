###What is a Snitch?

In a very simple terminology Snitch is how the nodes in the cluster know about the topology of the cluster. We all know that Cassandra does not follow master slave Logic and there is no master in Cassandra Cluster. If such the case, how do the nodes know about each other. 

**Ways to Define Snitch**

1. **Simple Snitch** --> Simple because it is default. But the problem with the simple snitch is that it can work only when the cluster is only one data center.

2. **PropertyFile Snitch** --> In this property file we will list the ip addresses of all the nodes in the cluster and we would also specify which data center and which rack the nodes is in. 
For example the listing would be `**123.456.789.000 = DC1:RAC1**`
Here it is mentioned that this address in the DataCenter1 and Rack1. This solves the problem with simple snitch. But the problem with this propertyFileSnitch is that when we add a new node we need to go the every node property file and add that list to each and every file which is definitely a tedious process when there are a lot of nodes involved.(It can though be solved using some scripting language). But still a tedious job!!!

3. **GossipingPropertyFile Snitch** --> This solves the above problem of addition of one/more nodes in the cluster.
 