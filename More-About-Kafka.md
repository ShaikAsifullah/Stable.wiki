Kafka provides seamless integration with producers and consumers without blocking the producers to publish their data and without letting the publishers know who their consumers are.

**So, Apache Kafka is a**

1.Open Source

2.Distributed

3.Partitioned

4.Replicated

5.Publish Subscribe 

Messaging system

**Why Kafka**

1. Persistent --> Kafka is designed with O(1) disk structure for constant time performance for any large data. With Kafka, messages are persisted on disk as well as replicated within the cluster to prevent data loss.

2. High Throughput --> Kafka is designed to work on commodity hardware that accepts large data (may be in MBs) read and writes from large number of clients

3. Distributed --> Being a Cluster centric design Kafka partitions the messages on its servers and thus distributing the consumptions. Kafka cluster can grow elastically and transparently without any downtime.

4. Multiple client support --> Different clients can be easily integrated.

5. Real Time --> Event produced by producers should immediately visible to consumers. 
You may go through this blog to know how twitter handles large data -- https://blog.twitter.com/2015/handling-five-billion-sessions-a-day-in-real-time
