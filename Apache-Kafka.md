an open-source stream-processing software platform developed by LinkedIn and donated to the Apache Software Foundation
- written in Scala and Java
# No animal, please.
![image](https://github.com/davidkhala/mq/assets/7227589/4d66ebc0-87ce-40ca-9c11-e5a8a2c5c79f)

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