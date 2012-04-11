# Preview: Workers
## Versions: 2.0

In version 1.1, the `fork()` method was added to the API, giving developers a way to implement parallel processing as easily as passing a callback. In Version 2.0, a second, in some ways more powerful option will be available: persistent, named Workers. 

Forking a PHP process on Linux is an expensive operation. If you had a daemon iterating every second and passing several callbacks to fork() each time, you can very quickly abuse system resources. Right now you have no other choice, `fork()` does not give you any control over the process after you create it. It will call the function you pass it, and then immediately die. 

The Named Workers feature is designed to give you more control and manage a number of persistent, long-living child processes. 

* Beta released on April 10th. Hope to merge the features into Trunk by May 1st. 
* For a more technical document, see: [How Named Workers Work](Named-Workers-Spec)
* Define and name Worker processes at Setup that can be used and reused for the life of your daemon process.
* Give Workers a concurrency factor that will determine how worker processes will be created. If you specify "3", it will allow up to 3 forked processes to be running simultaneously. The first Worker process is forked the first time you call one of its methods. After that, future method calls will reuse the first process. Additional processes are forked, up to the max, as needed. 
* Worker processes are watched and will be restarted if they fail, timeout, or at the auto_restart_interval set at the worker, similar to the daemon's own `$auto_restart_interval`. 
* Worker calls are asynchronous and non-blocking. 
* Arguments: You can pass any argument in your function-call that can be serialized by PHP. (Arrays, objects, scalar types, etc, all work fine).
* Return Values: Like arguments, you can return any serializable data-type from your worker methods and functions. However, since calls are made asynchronously, your daemon will not wait for the worker to complete: If you want to use the return value, you have to add an `onReturn` handler to the worker. This is a method or closure that will be called when the worker has returned. The Call information -- method name, arguments, status, and the return value -- are all passed to the function you set as the `onReturn` handler. 
* You can enforce timeouts on worker calls, and when they happen, timeouts are handled just like return values -- with an `onTimeout` handler. 
* You can call worker methods even if all worker processes are busy. These events are buffered and passed to workers as they are available. However, the buffer is not a fault tolerant work queue and should not be treated as such: If a daemon process dies with buffered events, they may be lost. There are a number of fantastic open source message queues, such as Redis, Gearman, Beanstalkd, Kestrel, and RabbitMQ, and if you want to be able to create jobs with a processing guarantee from your Daemon to workers, these solutions would fit the Daemon/Worker-Pool pattern very well. 
* The Worker API is very simple, and completely abstracts the complexity of process management and inter-process communication. You can call worker methods from your Daemon as-if they were local class methods. The call is intercepted by the Worker_Mediator class and passed as a message to the worker process. 

The Named Workers feature is being developed right now. You can see its progress in the NamedWorkers branch. If you're interested in contributing to the feature, send me a message. 
