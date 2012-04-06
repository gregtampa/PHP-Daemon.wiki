# Shane's PHP-Daemon Wish List

**This should be moved into Issues**

* <del>**Off The Shelf Logging**  
    The original log() method was 20 lines of code and did nothing but dump to stdout and file. Now, it's far more complex, makes decisions about alert distribution, log file rotation, etc. There are many better OTS logging libraries, Zend_Log comes to mind. Use it. Pick whatever library provides the easiest way for users to plug-in their own logging provider.</del>
    
    **Status:** I've come to think this is a bad idea. I have no interest in adding a dependency and integrating hundreds of lines of code into Core_Daemon without vetting it first. The current, simple logging code is working just fine. 

* <del>**Simple Signal Handlers**  
    <del>Right now there is no easy way to add per-daemon signal handlers. You have to overload the signal() method and re-create its functionality. Fail. Fix that.</del>

    **Status:** Fixed in 2.0 (Preview available in the 'NamedWorkers' branch) 

* <del>**Plugable Lock Provider: No more Memcached requirement**  
    Writing a heartbeat is an important feature for the stability of the daemon, but the mechanics of writing and reading the heartbeat should be abstracted. Core_Daemon should have no knowledge of Memcache or any other datastore. </del>

    - <del>**Step One:**   
    Create an IHeartbeat interface. Create a Heartbeat_Memcache class, move existing Memcache code into it with as little alteration as possible. </del>

    - <del>**Step Two:**   
    Remove any Memcache related functionality from the Core_Daemon class. Create a IDaemonPlugin interface that exposes a way for the Daemon to query that classes dependencies during startup. Logging and Heartbeat classes must implement that interface. </del>

    - <del>**Step Three:**  
    Produce a couple more Heartbeat providers... Redis, Flat File, others. </del>

    - **Step Four:**  
    <del>Create a provider that will listen on a socket. Much better system all-in-all but it'll take a bit to get there. Maybe do this before "Step Three"</del>
    
    **Status:** In 2.0 Lock providers are finally just implemented as plugins. File and Memcache providers are available. Would like to create Redis and APC versions soon. But a version that binds to a socket is too similar to the Heartbeat feature so it should be implemented in that way. 

* **A true Heartbeat mechanism**
In v1.0.1 a 'heartbeat' feature existed but all it really was, was a lock that was refreshed on each iteration of the daemon. In the next release, this was appropriately renamed and steps 1 thru 3 above were completed. Locking is still a core piece of functionality, but now Core\_Daemon has a dependency on a Lock plugin, which can be implemented in many ways, rather than the integrated lock and its corresponding memcached dependency.    
       
    A missing piece of functionality now is a _true_ heartbeat feature. So I'd like to implement a plugin that listens on a socket and responds to pings. This allows other daemons or other systems -- local or remote -- to verify that he daemon is both running and responsive. 

* <del>**Automatically create init.d scripts**
This is maybe the next thing I'll create. I think this will probably be a done as a separate script in /Core/Utils or something like that. </del>

    **Status:** This is available as an undocumented feature in v1.10. But it's done properly, using easily-editable templates in the /Templates directory. 

* **Unit Tests**  
Think about what parts of this library could be unit tested. 

* <del>**Better tools for forking**
Right now, creating a child process is as easy as passing a standard PHP callback to the fork() method. However, after that, the daemon developer is on his own. Managing and communicating with the forked process is all missing from Core_Daemon. The fork() method returns a pid after a successful fork, so a daemon developer can do all of these things himself. But there are some very useful features that I'd like to build into Core_Daemon: 
 - <del>Use pcntl functions to keep an array of the last (100?) forked processes. Include information like status (running or not?), duration, exit code (if applicable). 
 - <del>Have some concept of optionally naming a forked process and using that to lookup info in the array I just mentioned. Think like "StreamReader" or "LogWriter" or something. Could also use this functionality to help manage the special socket-based Heartbeat i mentioned above. 
 - <del>A simple async toolkit -- maybe passing a 2nd callback into fork() that's called when the process exits? 
 - <del>Use a combination of the 2 to create some way to express "Create a child process called LogWriter and keep it running"</del>

    **Status:** Available in v2.0. (Preview available in the 'NamedWorkers' branch) 
