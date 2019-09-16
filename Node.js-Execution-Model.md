# Node.js Execution Model

Node.js is a single threaded and event driven. This means that everything that happens in Node.js is part of an event. This can be a benefit from mutlithread, as it can bog down a system and make it run sluggishly. The downside of it is that the single thread imposes limitations, such as errors causing the entire process to crash, where a multithread would be able to handle that separately.

![Diagram of the Node.js Execution Model](https://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2012/10/1516152673node_event_loop.png)

This execution model allows the use of callbacks for each request. This is different from multithreads, which will stop all code running while a until an operation is completed.