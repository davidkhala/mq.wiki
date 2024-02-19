# Message type
## direct messages
Characteristics 
- **Ordered**: Delivered to subscribing clients in the order in which publishers publish them.
- **ACK optional**: Don't require acknowledgment of receipt by subscribing clients.
- Aren't spooled on the message bus for consuming clients.
- **Disposable**: Aren't retained for a client when it's not connected to an event broker. Can be discarded when congestion or system failures are encountered.

# Connect
## Source Connector
## Sink Connector
- [To Apache BEAM](https://solace.com/connectors/pubsub-beam-i-o/)
- [To GCP bucket](https://solace.com/connectors/pubsub-google-cloud-storage-producer/)
- [To Apache Spark](https://solace.com/connectors/apache-spark-connector/)
- [To Apache Spark Streaming](https://solace.com/connectors/spark-streaming-publisher/)
  - TODO: Spark Streaming deprecates, consider Spark Structured Streaming