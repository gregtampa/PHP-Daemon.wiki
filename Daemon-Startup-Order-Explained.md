# Daemon Startup Order Explained
## Versions: 2.0

It's important to understand what happens when your Daemon is started. It will let you put your own setup code in the appropriate places. 

1. **`__construct()`**
    * Parse any command-line options that were passed. If `-H`, `-i`, or `-I` were passed in, the request will be handled and the daemon will exit without ever returning from the constructor. 
    * If the -d option was passed in, the process will fork and begin running in the background. 
    * If you add a constructor to your daemon, you should call `parent::__construct()` at the **TOP** of your constructor. 

1. **`load_plugins()`**
    * If you implemented this method in your daemon, it will be called next. The plugins will be instantiated and their constructors will be called. 
    * In most cases, you will want to implement a Lock plugin. You can chose among the lock providers available in the /Lock directory or write your own extending the `Core_Lock` base class. This ensures only 1 instance of your daemon will be running at a time. 
    * From this point on, plugins will always have their `teardown()` method called as the daemon shuts down.  

1. **`load_workers()`**
  * Similar procedurally to `load_plugins`.
  * If you implemented this, it will be called next. Workers will be created. 
  * Worker lifecycle -- including `teardown()` will be handled implicitly. 

1. **`check_environment()`**
    * This method ensures your system has the capability to run the Daemon. It is called as early as possible in the startup process. 
    * It will check things like PHP version, the PCNTL extension, etc. 
    * It will call the `check_environment()` methods on all loaded Plugins to ensure their minimum requirements are met. 
    * You can add your own requirements by overloading this method, building an array of error messages, and passing that array to `parent::check_environment()`

1. **`init()`**
    * Setup signal handlers 
    * Call the `setup()` methods on all the loaded Plugins
    * Fire the `ON_INIT` event 
    * Call your `setup()` method 
    * Log a 'startup complete' message. 

1. **`setup()`**
    * This is where you should put any daemon-specific setup code. Open database connections, message queues, etc
    * If you intend to use Workers or the `fork()` method for parallel processing, you should be aware that in most cases you'll need to re-connect to the database in these child processes. To make that easy the `fork()` method accepts a `$run_setup` parameter. When it's `true`, your setup() method will be called automatically in your forked process. However, there may be things you don't need or want to be re-run in a child process. In that case, or if something is idempotent, you should wrap that setup code in an ` if (is_parent()) {} ` block.


All of these steps are done in-order, automatically, the first time you call `App_MyDaemon::getInstance()`. The `getInstance` method is the only way to instantiate your Daemon. It implements the singleton pattern and begins the process outlined here. 

The Daemon object it returns, though, is not controlling execution yet. To begin the event loop, you have invoke the `run()` method:

* **`run()`**
    * Calling this method will start the `while()` loop that keeps the daemon alive. 
    * Start the Daemon's internal clock.
    * Trigger auto-restarts when appropriate
    * Fire the `ON_RUN` event. 
    * Finally, it will call your `execute()` method.
    * All of these steps will continue in the `while()` loop until your daemon receives a shutdown signal. 