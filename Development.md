## Progress
#####[Report] 2015-09-01
* ***Anh***. 
  * Added multi-thread support for table server. A global parameter **_server_threads_** determines how many threads running at each table server. Each thread starts a dispatch loop that reads requests from the network queue and processes it (see _Server_ and _RequestDispatcher_ class). 
  * Evaluated multi-threaded table server. The figure below shows the speed-up for 16 workers (divided into 4,8 groups respectively). With 8 threads, the parameter collection latency at the work drops by a half.

         <a href="url"><img src="http://www.comp.nus.edu.sg/~dinhtta/latency.png" align="center" width=500px></a>. 
  * The improvement is attributed to the speed-up in per-request processing time at each server. To demonstrate this, we measured _waiting time_ for each request, computed as the duration from the time the request is received to when it is successfully processed (and removed from the queue). The result below shows that having more threads reduces the per-request processing time at each server. 

         <a href="url"><img src="http://www.comp.nus.edu.sg/~dinhtta/waiting_time.png" align="center" width=500px ></a>

#####[Report] 2015-04-01
* ***Anh***. Related work: _Minerva_[1,2], another framework for deep learning in which _parameter server_ is based on P2P architecture. Each worker runs a local parameter server, and the servers propagate updates via a gossip protocols (details of which are not clear). The P2P approach implies long propagation delays in update which could severely affect the overall convergence. Also, the question of how to select a topology that strikes a good trade-off between network overhead, update delays and convergence, seems non-trivial. One advantage of the P2P approach is to be able to distribute the update computation workload which the authors claim to limit scalability of the centralized, master-slave parameter server (one that we adopt). However, this limitation is exaggerated, as we have shown in running real applications that adding more machines to the parameter servers improve throughput almost linearly. The source code for this P2P-based parameter server has not been published.  

[1] _Minjie Wang et al._ A scalable and Topology Configurable Protocol for Distributed Parameter Synchronization. 

[2] http://sudnya.wordpress.com/2014/01/04/minerva-an-overview/

#####[Report] 2014-12-23
* ***WangSheng***. Redesigned the internal representation of distributed array: with the new partition representation, a reshaped array can be easily managed to check which part of the content is in local; it eases the process of fetching the content in a reshaped array, as we avoid transforming the shape back to the original one. Cleaned the API of distributed array. [TODO] The implementation of Shape, Partition and LocalArray are almost done, need to finish DistributedArray next. 

#####[Plan] 2014-12-16
* Implement Multi-Layer Perceptron and test without parameter servers to compare with H2O on MNIST dataset. *by wangwei, 1-2 weeks*.
* Measure how much processing time and how much network transfer time contribute to the overall latency. Use multiple threads for processing requests at the server process. *Anh - 1 week*. 


#####[Report] 2014-12-16
* ***WangWei***. Updated TableDelegate to support local parameter update which is applied when no parameter servers are started. Added a loop thread in TableDelegate to send requests and parse the response of get request from table servers to fill the fetched parameter data into Param objects. [TODO] considering adding a new request type UpdateGet which send a update request and get request together to avoid sending the two requests separately. 
* ***Anh***. Refactored communication and table server implementation. Underlying message passing implementation extends *Network* class (currently MPI implementation is used). Messages (both sent and received) are managed by a *NetworkService* class which has one thread for sending and another thread for receiving messages. Table servers are implemented by *GlobalTable* class which contains *Shard* class for storing key-value tuples. The key is of type *TKey*, value is of type *TVal*. Updates, gets, puts operations invoke user-defined handler which extends *TSHandler* class. 
* ***Anh***. Benchmark table server performance. 
  * *Setup*. 1-8 table servers. 16 workers with varying group sizes from 1-8 (each group containing 16-2 workers). Parameters are split with a threshold *t* (number of float values) from 5K-5M. 
  * *Methodology*. One worker first populates the table. Then all workers continuously update and get the data. Measure the time taken to fetch parameters from the server (*collect time*), and the average request *queue length* at the table servers. 
  * *Results*:
![Table Server performance](http://www.comp.nus.edu.sg/~dinhtta/table_servers.png)
  * *Discussion*: Adding more table server improves performance. Two factors affect performance: request queue length and the network transfer time. 

#####[Plan] 2014-12-08 
* Adding support of training without parameter server, i.e., only local updates, like H2O. *by wangwei, 1 week*.
* Test and analyze parameter server performance. *by anh, 1 week*.
* Refactoring distributed array using new partition representation. *by wangsheng, 2 weeks*.
* Test H2O and Deeplearning4J (training stacked auto-encoders and multi-layer perceptron on MNIST dataset).  *by zhaojin & kaiping, 3 weeks*.

## Documentation Style

#### Code Comment Style
We follow the [Doxygen](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html) style to add comments for the code. There are at least three points we need to follow,

1. **JAVADOC_AUTOREF** is enabled to write the comment block as,

    ````c++
    /**
     * brief description with a dot at the end.
     * detailed description.
     * @param
     * @param
     * @return
     */
    ```
2. One line comment should be like this (actually there are more choices. We use this one),

    ```c++    
    int num_procs; /**> total number of mpi processes */
    ```
    the comments after double slashes `//` will not be generated to the html API pages but are allowed.
3. Comments are apart from code should use macros like,

    ```c++   
    /**
     * \file this file, solver.h, contains two classes \class Solver and \class Prefetcher
     */
    ```

## Other Documentation
Other documentations include the guide to compile and run the program should be in Markdown format in [Documentation] (https://github.com/nudles/Lapis/wiki/Documentation) page. We may later include these documentations in our code base under doc/ folder and use JekyII to generate the html pages for these documentations.