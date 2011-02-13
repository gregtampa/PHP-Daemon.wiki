# Shane's PHP-Daemon Wish List

* **Off The Shelf Logging**  
    The original log() method was 20 lines of code and did nothing but dump to stdout and file. Now, it's far more complex, makes decisions about alert distribution, log file rotation, etc. There are many better OTS logging libraries, Zend_Log comes to mind. Use it. Pick whatever library provides the easiest way for users to plug-in their own logging provider. 

* **Simple Signal Handlers**  
    Right now there is no easy way to add per-daemon signal handlers. You have to overload the signal() method and re-create its functionality. Fail. Fix that. 

* **Plugable Heartbeat Provider: No more Memcached requirement**  
    Writing a heartbeat is an important feature for the stability of the daemon, but the mechanics of writing and reading the heartbeat should be abstracted. Core_Daemon should have no knowledge of Memcache or any other datastore. 

    - **Step One:**   
    Create an IHeartbeat interface. Create a Heartbeat_Memcache class, move existing Memcache code into it with as little alteration as possible. 

    - **Step Two:**   
    Remove any Memcache related functionality from the Core_Daemon class. Create a IDaemonPlugin interface that exposes a way for the Daemon to query that classes dependencies during startup. Logging and Heartbeat classes must implement that interface. 

    - **Step Three:**  
    Produce a couple more Heartbeat providers... Redis, Flat File, others. 

    * **Step Four:**  
    Create a provider that will listen on a socket. Much better system all-in-all but it'll take a bit to get there. Maybe do this before "Step Three"

* **Unit Tests**  
Desperately Needs Unit Tests.