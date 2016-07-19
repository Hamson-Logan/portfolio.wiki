####What is a Thread?

Thread in Java is an independent path of execution which is used to run two task in parallel. When two Threads run in parallel that is called multi-threading in Java.  is two ways to create threads, you can ether implement an interface or you can extend a class. Extending a class is the parent child relationship method of java and it is how a class gets methods and variables from a parent class. you can only extend one class or inherit from a single parent class. you can get around this with using interfaces.  

####What is a Runnable in Java?

Runnable represent a task in Java which is done by a Thread. java.lang.Runnable is an interface that only defines one method called run().

####What is Executor in Java?


The Executor is a framework that provides is a implementation of the java.util.concurrent.


####What is a Handler in java?
Handlers are there to let you send and use Message objects and Runnable objects that are associated with a thread's message queue. every Handler instance  has a single thread and that thread's message queue that it is tied too. new Handlers are bound to and have the same thread and message queue of the the one that they were created in.

