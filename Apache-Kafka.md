an open-source stream-processing software platform developed by LinkedIn and donated to the Apache Software Foundation
- written in Scala and Java
![image](https://github.com/user-attachments/assets/aaebc422-fdab-448b-b07a-b869bdfe1bd1)
![image](https://github.com/user-attachments/assets/e342ab7c-49a4-486e-a49a-727a6c1cd7c5)

![kafka-internal-produce](https://github.com/user-attachments/assets/24b69ff5-5998-4a0f-910f-fd0ad3b66ae0)
![kafka-internal-consume](https://github.com/user-attachments/assets/473d2e7b-edda-4656-a4fb-1d66d74fca99)


# No animal, please.
![image](https://github.com/davidkhala/mq/assets/7227589/4d66ebc0-87ce-40ca-9c11-e5a8a2c5c79f)

ZK design
- ZooKeeper负责存储Kafka的metadata，包括
  - Topic: partition #, replica 
  - Broker: address, healthy
  - Consumer group: registration, offset
- 当有新的Broker加入集群或者某个Broker出现故障时，其他节点可以通过ZooKeeper获取最新的Broker信息，从而进行相应的调整
- Strict Consistency: ZooKeeper通过观察机制（Watch），确保集群中所有节点看到的元数据是一致的。

KRaft

- Metadata Log
  - where metadata stored
  - like Kafka message log, metadata log is persistent and sequential
- Offset get stored in Kafka directly
- Consumer group 协调仍然由Controller node管理，但change on metadata通过Raft协议同步

# Kafka Streams
![image](https://github.com/user-attachments/assets/5d74cf16-1833-4a88-9f9a-70a45d991c1b)
A fluent, functional Java API (as Library) to handle complex operations like 
- grouping a stream by a key
- joining a stream
- Turn compacted topic into a table

# [Kafka Connect](https://kafka.apache.org/documentation/#connect)

## Sink
Provided by 
- Aiven OpenSource: https://github.com/Aiven-Open/gcs-connector-for-apache-kafka
- Confluent: https://docs.confluent.io/kafka-connectors/gcs-sink/current/overview.html
# Kafka broker
A Kafka broker is a server in the cluster this will receive and send the data. aka as node
- A Kafka cluster is a group of multiple Kafka brokers.
- Each Kafka broker is identified with an ID (integer).
- All the topic partitions data is Distributed across all brokers(load balanced). Each broker will have certain topic partitions.
- After connecting to any broker (bootstrap broker) you can have connectivity to the entire cluster.
- A good number to get started is 3 brokers. You can create any number of brokers you want no limit to that.

# Vendors
## Confluent
[ksqlDB](https://ksqldb.io/) is well worth checking out for developers looking to build streaming applications while taking advantage of their familiarity with relational databases.
## [strimzi](https://strimzi.io/)
Strimzi provides a way to run an Apache Kafka cluster on Kubernetes in various deployment configurations.
## bitnami
- https://github.com/bitnami/charts/tree/main/bitnami/kafka

## [provectus](https://github.com/provectus)
[kafka-ui](https://github.com/provectus/kafka-ui)


## [IBM Event Streams](https://cloud.ibm.com/catalog/services/event-streams)
- IBM Event Streams is a high-throughput message bus built with Apache Kafka.
- Lite plan (Free) is available in Region Dallas (us-south)
  - Offers access to **1 partition** in a multi-tenant Event Streams cluster.
## Oracle
- OCI Streaming Service
- Transactional Event Queues in Oracle Database
## AWS
- Amazon Managed Streaming for Apache Kafka (MSK)
