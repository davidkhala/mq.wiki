[vs-kafka](https://solace.com/vs-kafka/)

# Community
[PubSub+ for Developers](https://www.solace.dev/)

# Message type
## direct messages
Characteristics 
- **Ordered**: Delivered to subscribing clients in the order in which publishers publish them.
- **ACK optional**: Don't require acknowledgment of receipt by subscribing clients.
- **transient**: Aren't spooled on the message bus for consuming clients.
- **Disposable**: Aren't retained for a client when it's not connected to an event broker. Can be discarded when congestion or system failures are encountered.

Use cases
- Extremely high message rates and extremely low latency are required.
- **not guaranteed**: Consuming clients can tolerate message loss in the event of network congestion.
  - when: A client disconnects from an event broker while messages are being published.
  - when: A client fails to consume messages at the published rate and egress message buffer overflow results.
  - by Message Eliding
- **In-memory**:Messages don't need to be persisted for later delivery to slow or offline consumers.
- Messages must be efficiently published to a **large number of clients** with matching subscriptions.

### Message Eliding(delete) in Direct message 
Message eliding allows client applications to receive only the most current Direct messages published to topics that they subscribe to, at a rate they can manage, rather than queue up all messages.
- Cannot be applied on messages published by MQTT

Implement
- Published message must be flagged as eligible for message eliding
- Consuming Client is assigned a client profile that has eliding enabled, and has an eliding delay。 
  - delay interval time = 0: Any queued messages can be elided to provide only the most recent message for each topic
  - delay interval time = 200ms: A client application wants to receive at most five messages per second per topic.

Sample workflow
![image](https://github.com/davidkhala/mq/assets/7227589/f7dbad5d-b0ce-41a0-9af5-902dd16fb5db)

### Shared subscription

`$share` (mqtt format) or `#share` (solace format) in prefix indicates a Shared subscription

## Guaranteed Messaging
Characteristics
- **Ordered**: messages are delivered in the order they were published.
- **Spooled**?: It keeps messages that are tagged as persistent or non-persistent (rather than Direct) across event broker restarts by spooling them to persistent storage. 
### Active/standby consumers
with queue access type = "Exclusive" 

### Competing consumers
with queue access type = "Non-Exclusive"

load balanced mode, round-rogin distributing message to multiple active consumers
- the name might confuse you with multi-active db pattern, but not

### Non-Durable (Temporary) Queue
The lifespan is controlled by the consumer. The queue can be dynamically provisioned by consumer application only
- It can have only 1 consumer, the creator consumer
- With app defined name or an automatically generated name
- Must have permission

### Durable Queue
created by admin
- properties cannot be modified by client apps

# Connect
## Source Connector
## Sink Connector
- [To Apache BEAM](https://solace.com/connectors/pubsub-beam-i-o/)
- [To GCP bucket](https://solace.com/connectors/pubsub-google-cloud-storage-producer/)
- [To Apache Spark](https://solace.com/connectors/apache-spark-connector/)
- [To Apache Spark Streaming](https://solace.com/connectors/spark-streaming-publisher/)
  - TODO: Spark Streaming deprecates, consider Spark Structured Streaming

# Quiz
![image](https://github.com/davidkhala/mq/assets/7227589/1979b392-1ee9-4027-85c8-cbdabfe58877)
![image](https://github.com/davidkhala/mq/assets/7227589/1521ebae-f70f-4819-b292-9c662c66acb5)
![image](https://github.com/davidkhala/mq/assets/7227589/dff9aab1-8ee0-4268-be4a-ca0b13f47680)
![image](https://github.com/davidkhala/mq/assets/7227589/889620cd-5e8c-46ed-a50b-e6e1a0ae9771)
![image](https://github.com/davidkhala/mq/assets/7227589/75850e0b-2eb3-4596-86d2-585bf3eda030)


