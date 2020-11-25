Welcome to the azure-functions-kafka-extension wiki!

# Q&A

#### Q1. If I scale out with Elastic Premium Plan and run it on multiple instances, does each instance belong to the same Consumer Group?

Consumer group is based on the function not instance. For example, If the app contains only one function that belong to one consumer group. Then in scaling out each instance will belong to the same consumer group.

_java sample_

```java
@KafkaTrigger(topic = "",
        brokerList="",
        consumerGroup="",
        protocol = BrokerProtocol.SASLSSL,
        authenticationMode = BrokerAuthenticationMode.PLAIN,
        username = "",
        password = ""
)
```
#### Q2. Where is Kafka's offset shared? (I think, it is topic in Kafka server side.)
It is Kafka server side. Each topic contains the offset for each partition.

#### Q3. Do multiple instances share offsets in time and read the same message?
Given that the same consumer group is used, messages can be processed more than once, either by [Kafka](https://kafka.apache.org/documentation/#semantics) or due to a rebalance of partitions (amount of function instance changes). It is highly recommended to handle at-least once message delivery. Even though messages might be processed more than once, they will be always in order.

#### Q4. If the number of instances (consumers) is greater than the number of Kafka partitions, will there be a consumer that is not involved in the operation?
Generally speaking Number of instances cannot exceed the number of partitions. But if this happens the extra consumer will not be involved. 

#### Q5 My understanding is that this is similar to the number of partitions in Service Bus and is due to the time and use of message processing.
- **If the message is processed faster, the num of kafka partition < num of Consumer thinks that the issuer that becomes the idle will occur.**
- **If the message takes a long time to process, the num of kafka partition < num of Consumer is not a problem.**

If the messages is processed fast, then the system will scale down as there is no increase in the messages rate and messages does not increase 1000 unprocessed message.
If the messages is processed slowly, then the system will scale up to the number of partitions per topic per consumer group.
