**What is Zookeeper?**

In a very simple terms, Zookeeper is a service to which clients connect to. Zookeeper basically helps to manage and coordinate. The Question "What?" will be discovered soon. We all know Kafka is a distributed System and is built to use Zookeeper. And how it is used is the main theme of this page. Netflix Curator framework helps in understanding Zookeeper easy.

**Why Zookeeper?**

As mentioned in the documentation, it exposes a simple set of primitives that distributed applications can build upon to implement higher level services for synchronization, configuration maintenance, and groups and naming. It is designed to be easy to program to, and uses a data model styled after the familiar directory tree structure of file systems.

Coordination is not a simple task. While doing perfect co-ordination, it is possible to encounter Deadlocks and Race Conditions. The idea of Zookeeper is to relieve the responsibility of implementing and maintaining coordination services while trying to build distributed systems.

**Finally Zookeeper is**

### Simple

Distributed Systems are co-ordinated by shared hierarchal namespace. Think of Unix Style File System, We can happily ensure that it is really simple, Standard and definitely organized. Unlike a typical file system, which is designed for storage, ZooKeeper data is kept in-memory, which means ZooKeeper can achieve high throughput and low latency numbers.This namespace consists of data registers called zNodes.

Visualize Zookeeper as a giant synchronized properties file which can be used by different processes to know about the availability of the services and location of the available services and also how to connect to them. Zookeeper can be distributed across many machines and offers consistency with an algorithm similar to PAXOS for proposing and learning new values as well as accepting them.

