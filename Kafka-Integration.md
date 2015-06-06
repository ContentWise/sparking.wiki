## Kafka Integration
There are two approaches to integrate Kafka with Spark Streaming
 1. the old approach using Receivers and Kafka’s high-level API
 2. a new experimental approach (introduced in Spark 1.3) without using Receivers. 
They have different programming models, performance characteristics, and semantics guarantees. 

### Receiver-based approach
This approach uses a Receiver to receive the data, which is implemented using the Kafka high-level consumer API. The data received from Kafka through a Receiver is stored in Spark executors, and then data is processed.

Under default configuration, this approach can lose data under failures, to ensure zero-data loss, you have to additionally enable Write Ahead Logs in Spark Streaming, the WAL synchronously saves all the received Kafka data into write ahead logs on a distributed file system so all data can be recovered on failure.

Examples for this approach are:
 * KafkaSingleTopic
 * KafkaMultiTopics

These are the steps required to setup a kafka environment to test examples:
* **Start zookeeper & Kafka Broker**
  * `bin/zookeeper-server-start.sh config/zookeeper.properties`
  * `bin/kafka-server-start.sh config/server.properties`
* **Create topic(s)**: 
  * `bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic <TOPIC_NAME>` (for multi topics example create two topic with different name)
* **Start producer**
  *  you can use any producer, one of the simplest and that comes with kafka installation is the console producer that can be useful for testing purpose `bin/kafka-console-producer.sh --broker-list localhost:9092 --topic <TOPIC_NAME>`. Once started it will send any line you entered in the console.

Kafka examples require the following input parameters:
 * **KafkaSingleTopic**:
  * _<spark_master>_: local[*], local[3] or spark://host:port 
  * _<topic_name>_: name of kafka topic
  * _<zookeeper host:port>_: host:port of zookeeper server (e.g. localhost:2181)
 * **KafkaMultiTopics**
  * _<spark_master>_: local[*], local[3] or spark://host:port 
  * _<topic_names>_: a comma separated string of topic names
  * _<zookeeper host:port>_: host:port of zookeeper server (e.g. localhost:2181)

**Level of Parallelism in Data Receiving**

Receiving data over the network (like Kafka, Flume, socket, etc.) requires the data to deserialized and stored in Spark. 

If the data receiving becomes a bottleneck in the system, then consider parallelizing the data receiving. **Note that each input DStream creates a single receiver (running on a worker machine) that receives a single stream of data**.

Receiving multiple data streams can therefore be achieved by creating multiple input DStreams and configuring them to receive different partitions of the data stream from the source(s). An example is Kafka input DStream receiving two topics of data, it can be split into two Kafka input streams, each receiving only one topic. This would run **two receivers on two workers**, thus allowing data to be received in parallel, and increasing overall throughput. These multiple DStream can be unioned together to create a single DStream (see Kafka multiple topic example)

### Direct approach
`Work in progress...`