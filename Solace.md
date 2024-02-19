# Message type
## direct messages
Characteristics 
- **Ordered**: Delivered to subscribing clients in the order in which publishers publish them.
- **ACK optional**: Don't require acknowledgment of receipt by subscribing clients.
- Aren't spooled on the message bus for consuming clients.
- **Disposable**: Aren't retained for a client when it's not connected to an event broker. Can be discarded when congestion or system failures are encountered.

Use cases
- Extremely high message rates and extremely low latency are required.
- **not guaranteed**: Consuming clients can tolerate message loss in the event of network congestion.
  - when: A client disconnects from an event broker while messages are being published.
  - when: A client fails to consume messages at the published rate and egress message buffer overflow results.
- **In-memory**:Messages don't need to be persisted for later delivery to slow or offline consumers.
- Messages must be efficiently published to a **large number of clients** with matching subscriptions.

# Shared subscription
![image](https://github.com/davidkhala/mq/assets/7227589/f350071a-9dc0-4db4-b172-cf51a9030623)
`$share` (mqtt format) or `#share` (solace format) in prefix indicates a Shared subscription

# Connect
## Source Connector
## Sink Connector
- [To Apache BEAM](https://solace.com/connectors/pubsub-beam-i-o/)
- [To GCP bucket](https://solace.com/connectors/pubsub-google-cloud-storage-producer/)
- [To Apache Spark](https://solace.com/connectors/apache-spark-connector/)
- [To Apache Spark Streaming](https://solace.com/connectors/spark-streaming-publisher/)
  - TODO: Spark Streaming deprecates, consider Spark Structured Streaming