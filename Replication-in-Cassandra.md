### What is Replication?

Replication or creating Replicas or duplicates, which is an important part of Cassandra where the data we stored gets obviously distributed but can be replicated as well. But this Replication is assigned by the user when the database the defined. The key to be used is --replication-factor. 

Replication Factor is the number of instances of the data present in a given database. Suppose say, you want to store "MyDATA" and had provided replication factor as 3, it will store the data "MyData" 3 times in say different partitions or somewhere else but their location is maintained, which will be useful in case of data loss.

AND YES, replication factor can be defined as 1, but normally 2, 3 or more is specified, so that when if one node goes down, there is atleast one replica of the data and hence there is no data loss.

