Welcome to the MQ wiki!

[Concept: Event Driven](https://github.com/davidkhala/As-Architect/blob/main/concepts/tech/event-driven.md)


# They are also mq
- [AWS SQS](https://github.com/davidkhala/aws-collections/wiki/SQS,-SNS,-Kinesis#sqs)
- [OCI Queue](https://github.com/davidkhala/oci-collection/wiki/OCI-Queue)
- [GCP Pub/Sub](https://github.com/davidkhala/gcp-collections/wiki/Pub-Sub)

Local source
- [confluent](https://github.com/davidkhala/mq/tree/main/confluent)

# Ref
- [IBM: Message queue vs. …](https://www.ibm.com/cloud/learn/message-queues#toc-message-qu-MSaazifj)
## Performance Compare
[来源](https://img-blog.csdnimg.cn/20200419090108419.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2thaWppeGlu,size_16,color_FFFFFF,t_70)
| 产品 | 单机吞吐量 | topic数量对吞吐量的影响| 时效性(latency)| 可用性 | 消息可靠性 | 功能 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| ActiveMQ | 10k | | millisecond | 主从架构 | 有概率丢数据 | 功能高度完备 | 
| RabbitMQ | 10k | | microsecond | 主从架构 | 基本不丢 | 并发优秀 | 
| RocketMQ | 100k | 当topic > 1k,吞吐量会小幅下降 | microsecond | 分布式架构| 通过配置优化，可以0丢失 | 分布式， 功能较完备| 
| Kafka | 100k | 当topic > 100,吞吐量会大幅下降 | microsecond | 分布式架构 | 通过配置优化，可以0丢失 | 功能简单 |

[Benchmarking Kafka vs. Pulsar vs. RabbitMQ: Which is Fastest?](https://www.confluent.io/blog/kafka-fastest-messaging-system/?utm_medium=sem&utm_source=google&utm_campaign=ch.sem_br.nonbrand_tp.prs_tgt.kafka_mt.xct_rgn.apac_lng.eng_dv.all_con.kafka-rabbitMQ&utm_term=kafka%20vs%20rabbitmq&creative=&device=c&placement=&gclid=Cj0KCQjwxdSHBhCdARIsAG6zhlXoeom_KQLCIbxDLuLc4nbDHJVZXQCUXCLG6zBnwx_6JqGI0XLhW-EaAv-cEALw_wcB)
