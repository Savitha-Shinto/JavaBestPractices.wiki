# Request Response Model/Client-server Model 

A client, typically a web browser, sends a request for a resource to a server, and the server sends back a response corresponding to the resource
 

In the below example, the user is uploading a video to YouTube using microservice architecture which includes multiple service.

Upload service, uploads the video
Compress service, compress the video
Format service formats the video 
And finally, notification service which tells the user the upload is happened successfully.
 

In below diagram, all services are tightly coupled and every service knows about every other service in the chain. If anything breaks in the middle of the chain the whole request will be broken. 

Or If you put any obstacle or network issues in the middle part of the chain or anywhere in the chain, the whole request will be broken.

And you don’t know this service is finished or not. That’s the problem in request response model especially if you have chain with multiple services.

In another scenario, if you wanted to add one more service in the middle and a service in the middle wanted to send messages to multiple services, then this topology gets really complicated


 

      Pros

 

This approach is better for simple application where only two service communicate each other
Stateless 
Scalable at the receiver end 
 

Cons

 

Bad for multiple receiver. If you insert more service in the middle of the chain then its bad. This introduce highly couple. Lots of Services talking to each other this produces high coupling which means services starts knowing each other.  Knowing each other is bad and we want Software to be as oblivious as possible of the system.
Client and server have to be running. Both have to be online to communicate
Chaining, circuit breaking, retries are the problems in the Request and Response.
 

PUBLISHER / SUBSCRIBER PATTERN

 

The publish/subscribe pattern is very easy to understand. The main idea is to have a central point where all the publishers will publish the information to a central place, in Kafka it’s called topics and the consumer application subscribers for the messages and consume it. 

In the image below, where upload service is a publisher who publishes the message to a topics and other services subscriber for the messages and consume its and publish back the message to the topics 

This pattern is good for micro services. Here all the services are loosely coupled and operates independently. 

For example: 

When you fix a bug or extend a functionality in a service that change will not affect the other services. 
In another scenario, if you wanted to add one more consumer service then this will also be easily done. 
If one of the services is broken or goes offline again it will not affect communication, when the offline or broken service comes back, then it will resume from its previous left offset. 
 

The offset is a simple integer number that is used by Kafka to maintain the current position of a consumer.  The current offset is a pointer to the last record that Kafka has already sent to a consumer in the most recent poll. So, the consumer doesn't get the same record twice because of the current offset.

 

 



 

Loose coupling

Publishers are loosely coupled to subscribers, and need not even know of their existence. With the topic being the focus, publishers and subscribers are allowed to remain ignorant of system topology. Each can continue to operate as per normal independently of the other. In the traditional tightly coupled client server model, the client cannot post messages to the server while the server process is not running, nor can the server receive messages unless the client is running.  The less thing that couple each other than its easy to scale and the system can be modified easily, because you smartly change one thing without breaking the whole system. The moment your service is depend on 700 services then any small change can break any of these 700 clients right away.

Scalability

 Pub/sub provides the opportunity for better scalability than traditional client-server, through parallel operation, message caching, tree-based or network-based routing, etc

 


