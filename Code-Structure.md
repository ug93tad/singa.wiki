### Parameter Server
#### Main classes

<a href="http://www.comp.nus.edu.sg/~dinhtta/uml.jpg"><img src="http://www.comp.nus.edu.sg/~dinhtta/uml.jpg?dummy=12345" align="center" width=90% height=90%></a> 

* **NetworkService**: provide access to the network (sending and receiving messages). It maintains a queue for received messages, implemented by NetworkQueue. 
* **RequestDispatcher**: pick up next message (request) from the queue, and invoked a method (callback) to process them. 
* **TableServer**: provide access to the data table (parameters). Register callbacks for different types of requests to RequestDispatcher.  
* **GlobalTable**: implement the table. Data is partitioned into multiple Shard objects per table. User-defined consistency model supported by extending TableServerHandler for each table. 

#### Data types

<a href="http://www.comp.nus.edu.sg/~dinhtta/type.jpg"><img src="http://www.comp.nus.edu.sg/~dinhtta/type.jpg?dummpy=12345" align="center" width=50% height=50%></a>

Table related messages are either of type **RequestBase** which contains different types of request, or of type **TableData** containing a key-value tuple.

#### Control flow and thread model

<a href="http://www.comp.nus.edu.sg/~dinhtta/threads.jpg"><img src="http://www.comp.nus.edu.sg/~dinhtta/threads.jpg?dummpy=12345" align="center" width=100% height=100%></a>. 


The figure above shows how a GET request sent from a worker is processed by the table server. The control flow for other types of requests are similar. At the server side, there are at least 3 threads running at any time: two by NetworkService for sending and receiving message, and at least one by the RequestDispatcher for dispatching requests. 

