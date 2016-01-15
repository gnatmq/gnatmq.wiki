# GnatMQ performance

## Message throughput
Running the broker on a A3 Cloud Service the maximum message throughput is around 1200 messages pr second.

## Bottlenecks
The by far biggest bottleneck is the "GetSubscriptionsByTopic(string topic)" method in the MqttSubscriberManager

## Deadlock
There is a deadlock somewhere in the code (dunno where yet)

## Other potential performance issues
There are quite a lot of threads being used (4 pr connection) which at some point will become a performance problem
The publish and subscribe managers are both locking quite a bit, which will be an issue with a lot of messages/connections