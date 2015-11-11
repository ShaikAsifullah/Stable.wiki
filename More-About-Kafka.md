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

 Kafka also supports parallel data loading in the Hadoop systems.

**Finally, Why Kafka?**

There is data everywhere. Data coming from different sources. Data producing more data when doing data processing or transformation and data comes very fast. Handling such large volume of data is a real challenge which has been to some extent can be helped using Logs and Hadoop. But this is a traditional method now. This data is typically handled by logging and traditional log aggregation solutions due to high throughput (millions of messages per second). These traditional solutions are the viable solutions for providing logging data to an offline analysis system such as Hadoop. However, the solutions are very limiting for building real-time processing systems.

Now a days, activity data is also a part of production data and all this data is used for analysis. Of course to provide with good experience. You can be more inspired with Kafka when you think of these examples. Examples such as Search based relevance, recommendations based on the user interests, Popularity and reliability and usefulness, Sentiment Analysis, Internet Security when using spam or unauthorized data access, Device sensors in multiple stores, Tracking etc.. All this generate lots and lots of handle and to handle this data and process this data is a real challenge and this can be solved to large extent using Kafka.

Apache Kafka aims to unify offline and online processing by providing a mechanism for parallel load in Hadoop systems as well as the ability to partition real-time consumption over a cluster of machines. Kafka can be compared with Scribe or Flume as it is useful for processing activity stream data; but from the architecture perspective, it is closer to traditional messaging systems such as ActiveMQ or RabitMQ.
