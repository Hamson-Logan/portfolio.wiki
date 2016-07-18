####What is a Thread?

Thread in Java is an independent path of execution which is used to run two task in parallel. When two Threads run in parallel that is called multi-threading in Java.  is two ways to create threads, you can ether implement an interface or you can extend a class. Extending a class is the parent child relationship method of java and it is how a class gets methods and variables from a parent class. you can only extend one class or inherit from a single parent class. you can get around this with using interfaces.  

####What is a Runnable in Java?

Runnable represent a task in Java which is done by a Thread. java.lang.Runnable is an interface that only defines one method called run().

####What is Executor in Java?


The Executor is a framework that provides is a implementation of the java.util.concurrent.Executor interface, The 

A Handler allows you to send and process Message and Runnable objects associated with a thread's MessageQueue. Each Handler instance is associated with a single thread and that thread's message queue. When you create a new Handler, it is bound to the thread / message queue of the thread that is creating it -- from that point on, it will deliver messages and runnables to that message queue and execute them as they come out of the message queue.

There are two main uses for a Handler: (1) to schedule messages and runnables to be executed as some point in the future; and (2) to enqueue an action to be performed on a different thread than your own.