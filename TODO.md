# Shane's PHP-Daemon Wish List

* <del>**Off The Shelf Logging**  
    The original log() method was 20 lines of code and did nothing but dump to stdout and file. Now, it's far more complex, makes decisions about alert distribution, log file rotation, etc. There are many better OTS logging libraries, Zend_Log comes to mind. Use it. Pick whatever library provides the easiest way for users to plug-in their own logging provider.</del>
    
    **Update:** I've come to think this is a bad idea. I have no interest in adding a dependency and integrating hundreds of lines of code into Core_Daemon without vetting it first. The current, simple logging code is working just fine. 

* **Simple Signal Handlers**  
    Right now there is no easy way to add per-daemon signal handlers. You have to overload the signal() method and re-create its functionality. Fail. Fix that. 

* **Plugable Lock Provider: No more Memcached requirement**  
    Writing a heartbeat is an important feature for the stability of the daemon, but the mechanics of writing and reading the heartbeat should be abstracted. Core_Daemon should have no knowledge of Memcache or any other datastore. </del>

    - <del>**Step One:**   
    Create an IHeartbeat interface. Create a Heartbeat_Memcache class, move existing Memcache code into it with as little alteration as possible. </del>

    - <del>**Step Two:**   
    Remove any Memcache related functionality from the Core_Daemon class. Create a IDaemonPlugin interface that exposes a way for the Daemon to query that classes dependencies during startup. Logging and Heartbeat classes must implement that interface. </del>

    - <del>**Step Three:**  
    Produce a couple more Heartbeat providers... Redis, Flat File, others. </del>

    - **Step Four:**  
    Create a provider that will listen on a socket. Much better system all-in-all but it'll take a bit to get there. Maybe do this before "Step Three"

* **A true Heartbeat mechanism**
In v1.0.1 a 'heartbeat' feature existed but all it really was, was a lock that was refreshed on each iteration of the daemon. In the next release, this was appropriately renamed and steps 1 thru 3 above were completed. Locking is still a core piece of functionality, but now Core\_Daemon has a dependency on a Lock plugin, which can be implemented in many ways, rather than the integrated lock and its corresponding memcached dependency.    
       
    A missing piece of functionality now is a _true_ heartbeat feature. So I'd like to implement a plugin that listens on a socket and responds to pings. This allows other daemons or other systems -- local or remote -- to verify that he daemon is both running and responsive. 

* **Automatically create init.d scripts**
This is maybe the next thing I'll create. I think this will probably be a done as a separate script in /Core/Utils or something like that. 

* **Unit Tests**  
Desperately Needs Unit Tests.