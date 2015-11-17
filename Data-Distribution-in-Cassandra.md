### Data Distribution
Data Distribution is done through consistent hashing so as to strive for even distribution of data across nodes in a cluster. Rather than all the rows of a table existing in a single node, the rows are distributed across the nodes in the cluster in an attempt to evenly spread the load of the table's data.

1. To Distribute across the nodes, a partitioner is used.

2. A partitioner uses an algorithm to decide which node the row will go to.

3. The default Partitioner in Cassandra is MurMur3.

MurMur3 takes the first element in the row( It can be customized to consider any number of elements or any element in the row) and that generates a unique number ranging from 2^-63 to  2^63

Each node is responsible for the token nodes between its end point and the end point of the previous node. So all the rows that belong to that range would be accepted by that node. And that end point node can be calculated using the Murmur3 Calculator. Google it.

