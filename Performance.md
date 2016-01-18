# GnatMQ performance

## Message throughput
Running the broker on a A3 size Azure Cloud Service the maximum message throughput is around 1200 messages pr second (Qos 1).

## Bottlenecks
The by far biggest bottleneck is the "GetSubscriptionsByTopic(string topic)" method in the MqttSubscriberManager

## Extensive locking
Due to maintaining compatibility with other .NET platforms than <= 4.5 GnatMQ does not use ConcurrentCollections, but in stead relies on locking, which is slower than concurrent collections would be

## Other potential performance issues
There are quite a lot of threads being used (4 pr connection) which at some point will become a performance problem
The publish and subscribe managers are both locking quite a bit, which will be an issue with a lot of messages/connections