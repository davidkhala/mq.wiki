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

## Migrate out towards
https://hackernoon.com/a-detailed-guide-to-using-apache-storm-8kd53vik
- Apache Nifi
- Apache Flink



