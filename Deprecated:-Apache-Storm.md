https://nexocode.com/blog/posts/what-is-apache-storm/

Keywords: real-time data processing

Released in 2014

## Source
- Apache Kafka
- Flume
## Sink
- Apache Cassandra
- HBase
- HDFS

# [Trident](https://storm.apache.org/releases/current/Trident-tutorial.html)
A high-level abstraction on top of Apache Storm
- It adds complexity to a Storm topology, lowers performance and generates state
- It provides `exactly once` processing semantics than default `at least once` in Apache Storm

# Vendors
AWS: Amazon Kinesis Data Analytics for Java Applications
- It Supports running your Apache Storm applications in a fully-managed environment.

GCP: Google Cloud Dataproc
- [BYO] deploy Apache Storm on managed Hadoop or Spark cluster

# Limit
- It is not designed for batch processing (classic ETL)
- Complexity of Bring your own implement
  - You must implement state management yourself
  - No built-in mechanism for managing resources

# [Deprecate in Cloudera](https://blog.cloudera.com/replace-and-boost-your-apache-storm-topologies-with-apache-nifi-flows/)
- Deprecated in the Cloudera Data Platform in favor of Apache Flink
- Apache Nifi as alternative for
  - Simpler event processing solution
  - no-code: drag-and-drop than coding in Java
  - part of Cloudera Flow Management 



