> Data is treated as an unbounded sequence of events.
- share-nothing architecture
- Local + Checkpoint State
  - Local to TaskManager: memory, RocksDB
  - Checkpoint: persist local state snapshot to remote HDFS/S3 
- Written in Java：兼容hadoop
# Connect

## Connectors
- [DataStream connector](https://nightlies.apache.org/flink/flink-docs-master/docs/connectors/datastream/overview/)
- [Table API (SQL) connector](https://nightlies.apache.org/flink/flink-docs-master/docs/connectors/table/overview/)


# Vendor
- https://www.ververica.com/
- [Flink on AWS Kinesis]
- Confluent
- Aiven