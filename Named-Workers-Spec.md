# How Workers Work
## Version 2.0

In the [Named Workers Preview](https://github.com/shaneharter/PHP-Daemon/wiki/Named-Workers) you can read a functional overview of the new Named Workers feature in 2.0. I wanted to write this to share specific details without making the summary look like API documentation. 

### The Genesis 
Last year I released a version of PHP Simple Daemon (PHPSD) that included the `fork()` method. It's a simple, thin wrapper around `pcntl_fork` that lets you pass-in a callback. It will instantly fork the process. Your parent will return and run the next line of code in just microseconds, and behind the scenes your OS is cloning the entire process. When the clone is done, the fork() method runs some boilerplate code and then executes that callback. When it's done, the process exits and the parent process is notified. 

It's notified, but it doesn't care. Forks are ad-hoc. The Daemon doesn't track them, limit them, or really even care about them. You are responsible to use them wisely with the caveat that: systematically, forks are expensive. You can totally kill system performance if you fork too much, inside a tight loop. 

Thinking about all that, I had the idea to build a PHP implementation of the concepts behind HTML5 WebWorkers. 

### The Goals
* Make it easy to define workers the same way you can currently use plugins. Give them an alias. Pass in an object or a function. Give it a few settings, then you're done. 
* Make using a worker look indistinguishable from calling a normal method. 
* Allow users to turn a worker into a worker-pool as easily as passing-in the number of concurrent workers that should be started. 
* Use performance data to intelligently manage the workers: If the daemon is idle, it might be a good time to do housekeeping tasks. 

### The Implementation 
A few changes were made to the `Core_Daemon` class to support these requirements -- the largest being an integrated event/callback system and an updated clock that tracks recent daemon performance data. But nearly all of the implementation is done in the `Core_Worker_Mediator` class (and it's Object and Function adapters).  

* When you use the `Core_Daemon::worker` method, passing it an alias and an object, behind the scenes it is creating a Mediator instance, and passing it your object. The mediator is set at the alias you give it, eg `$this->MyAlias`. 
* The Mediator implements __call and __invoke magic methods. So when you call `$this->MyAlias()` it will be handled by `__invoke`, which looks on your supplied object for an "execute" method. 
* When you call anything else, eg `$this->MyAlias->analyzeWidget($loadsOfData)` the `__call` method will intercept your call. If your underlying worker class has a public `analyzeWidget` method, the magic begins:
  * Your call, and some metadata, are put in a stdClass struct. This is a "Call Struct". 
  * The Call Struct is written to a shared memory block maintained by the Operating System. The ID of the block is saved. 
  * A message is added to SystemV Message Queue with the ID of the memory block. 
  * Your worker process is perpetually listening for messages on that queue address. When it gets one, it reads the ID of the memory block and copies the Call Struct into a local variable.
  * Before actually calling the encoded method, it writes an Ack message back to the message queue that lets the Mediator know that the call is running. It calls the method.
  * when it's done, any return data is added to the Call Struct, and the struct is updated in shared memory. It sends a second Ack message to the Mediator, who reads the call struct from shared memory back into the process. 
  * When the Mediator receives this 2nd ack, it calls the onReturn callback, if one has been set, and passes it the call struct. 

* The Mediator attempts to select an optimal forking strategy based on how tight your daemon's event loop_interval is. This excerpt from the Mediator's docblock explains it:
  
        @example self::LAZY
        In Lazy forking, the first worker is forked the first time a worker method is called. 
        At that time, only one process is forked, regardless of how many concurrent workers you've set using workers(). 
        When subsequent worker methods are called, additional workers will be forked (up to the workers() limit), 
        if the existing workers are currently busy. Work prefers to be assigned to existing workers. 
        This strategy is used when daemon loop_intervals are over 2 seconds. 
        The fork itself could cause shorter loop intervals to run too long.
     
        @example self::MIXED
        In Mixed forking, the first worker is forked the first time a worker method is called. 
        At that time, ALL worker processes are forked, up to the limit set in workers().
     
        This strategy is used when daemon loop_intervals in intervals shorter than we use for self::LAZY. 
        We want to save time/RAM by forking only if necessary, but when we fork, we want to do it all at once.
     
        @example self::AGGRESSIVE
        In Aggressive forking, all the worker processes are forked during daemon startup. 
        This strategy is used for short loop intervals.`

* Currently, the strategy is set when the worker is created, looking only at the loop interval. Soon, I'd like to begin looking more at daemon performance and idle time in the event loop than the length of the loop. For example, if we know the average mean duration of a loop iteration is 0.9 seconds on a 1 second loop_interval, and we have an iteration that takes only 0.2 seconds, we could switch from MIXED to AGGRESSIVE, and fork the worker processes there. 

### Conclusion
I'll add more to this during the beta period, and of course you can review the code in the Named Workers branch. 