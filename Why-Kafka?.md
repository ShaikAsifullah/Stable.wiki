First to have to broad understanding, Kafka is Messaging system. Lets pose these questions to ourselves to have clear understanding since we chose "Why Kafka" over "What is Kafka".

**What is a Messaging System?**

Messaging system is to communicate through messages over connected systems. The most common messaging system today is email where users communicate to one another. But Kafka(which is definitely a messaging system) is different than email. 

**What type of messaging system is kafka ?** 

Kafka is general purpose messaging system. Yes being general it provides yet powerful features. It provides Scalable, Durable and Reliable system and in performance wise it is brilliantly fast. Kafka is a distributed publish subscribe messaging system to be very precise. Producers produce the data, while the consumers consume the data. System is ideal if rate of production is equal to rate of consumption. But Ideal exists only in imagination, it can't be seen nor experienced in this unreal world. To meet the ideal you need to ideal. Ok Enough of philosophy!!! Rate of production and Consumption always differs. 

**But wait Kafka is publish subscribe messaging system**

Here Producers produce data for multiple consumers and Consumers consume data from multiple producers. Here you can smell that producer should know to which consumer it should send the data. Aren't we imposing more responsibilities on producers? Yes we are... Producers only duty should be producing data and not bothering about to whom all it should send. But One thing is that it must send data to at least some one. Producers should produce data and send to one resource and that resource can act as the center(BROKER) between producer and consumer. Consider the analogy of apps, some producer develops the app and just make it online(on google play or some other service) and users (consumers) do not directly download that app from its producer but from the online. Here Online is the broker from which consumer consumes message. And yes all this because to say that "KAFKA ACTS AS A BROKER". 

**What exactly is in Kafka?**

Kafka is just a term for a cluster of Servers where each server is a broker. Producers publish their data to that cluster and consumer consumes data from that cluster. This makes us to call producers as Publishers now, because they only publish the data. 

**Now in Kafka's terms**

Kafka maintains the supply of tweets into categories. Like any normal book seller do. Sorting the books he got so as to provide the books to the customers easily with out the need to find through all the books he had. Kafka categorizes messages into TOPICS. And Consumers subscribe to those TOPICS. Now we can happily call consumers as subscribers in KAFKA system. And this also implies Kafka also helps in improving the latency.

**Terms to know before attending KAFKA meetings**

1. Publishers
2. Subscribers
3. Topics
4. BROKER(Very own kafka)
5. KAFKA(Not the Writer ok)

**But How Kafka a distributed System ?** 

Reason is because of Replication. Yes, Kafka replicates Topics across multiple nodes. Kafka partitions the topics and replicates them across multiple nodes, making it distributed. And also making it more reliable. Reliability ensures Replication of data, support to multiple subscribers, and automatically balancing consumers in case of failure.

**Topics in Kafka**

Kafka is built as a novel messaging system for log processing. There are several nice uses using partitions in Kafka Cluster. We don't want to store all our data in one just instance and put all the load on that poor instance. Instead, the better option would be having multiple instances so that we have reliability and also most importantly parallel processing. All this is because to increase the throughput. More instances is directly proportional to higher chance of more throughput. 

**Topics At Work**

When a publisher sends messages, each message is attached with a key and the rule is that Messages having the same key belong to the same partition. Hereby the producer assures that all messages with the same key arrive at the same partition. Again each topic maintains a partitioned logs. The messages in the partitions are attached with an id which is identified as the Offset to uniquely identify each message inside the partition.

**Retention of DATA within Kafka**

The Kafka cluster retains all published messages—whether or not they have been consumed—for a configurable period of time. For example if the log retention is set to two days, then for the two days after a message is published it is available for consumption, after which it will be discarded to free up space. Kafka's performance is effectively constant with respect to data size so retaining lots of data is not a problem.

