In this article, we describe our design for workers and servers that are multi-threaded and use ZeroMQ for communication. The design allows for different network topologies as explained in the [previous article](http://www.comp.nus.edu.sg/~dbsystem/singa/development,%20documentation/2015/03/12/parameter-management/).

**Why ZeroMQ?** Our previous design used MPI for communication between SINGA processes. But MPI is a poor choice when it comes to failure recovery, because failure at one node brings down the entire MPI cluster. ZeroMQ, on the other hand, is fault tolerant in the sense that one node failure does not affect the other nodes. ZeroMQ consists of several basic communication patterns that can be easily combined to create more complex network topologies. 

# Overview
![Figure 1](http://www.comp.nus.edu.sg/~dinhtta/param_server.jpg)

Both workers and servers consist of one main thread and multiple background threads. The main thread sets up communication sockets with other processes and with the background threads. Its main job is to forward messages between different sockets. The worker and server logic are performed by the backgrounds threads. 

## Server sockets
The server has one front-end ROUTER socket to receive requests from the workers and other servers. ROUTER socket is used because it allows for responses messages to be routed back to the correct recipients. 

Server background threads are called **PMServers**. They connect to the main thread via an _in-proc_ DEALER socket. When the server receives a request, it distribute the request fairly to one of the background thread by simply forwarding to the DEALER socket. This DEALER-DEALER pattern implements a simple form of load balancing. 

As explained previously in the [APIs](http://www.comp.nus.edu.sg/~dbsystem/singa/development,%20documentation/2015/03/12/parameter-management/) for parameter management, depending on the consistency model some requests may not be processed immediately but rather have to be re-queued. Such re-queueing is implemented by having each PMServer instance connects directly to the front-end ROUTER socket. More specifically, when the PMServer decides that a message has to be requeued, it sends the messages to the front-end ROUTER socket which treats the message as another request arriving form the network and queues it for processing. 

A server communicates with another server, for example in the replicated server architecture, by having  DEALER sockets connecting to each of its neighbors' front-end sockets. Note that we opt for DEALER-ROUTER  instead of ROUTER-ROUTER pattern to avoid complexity in the handshake process between ROUTER sockets. Furthermore, the request-reply pattern supported by DEALER-ROUTER is sufficient to implement synchronization between servers. 

## Worker sockets
Goes here

# Parameter Shard
Goes here

# Messages
![Figure 2](http://www.comp.nus.edu.sg/~dinhtta/messages.jpg)

# Topology
Example of topology.conf file goes here
