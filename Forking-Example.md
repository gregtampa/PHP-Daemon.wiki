# Forking Example
## Versions: 1.1, 2.0

You may want to run certain types of tasks in parallel by spawning a child process. This is quite easy to do. Before examples, though, a word of caution: 

Forking is an advanced feature of the Daemon and there is no built-in mechanisms to manage or clean-up child processes. This library allows us to rapidly create stable daemons in our production systems by abstracting away the complexity, including the primary while() loop. A trade-off is that execute(), in a PHP-Daemon, is blocking. You can set the loop iteration interval to 0.5 (half a second) but if your execute() method take 5 seconds to complete, the next execute() will not be called until that first, 5-second-long call is returned. Doing it any other way makes Daemons that are far more brittle and need to have a lot of code to ensure that these multiple simultaneous instances aren't stepping on each other. 

**By forking, you are venturing into that dangerous territory. Do so at your own risk. Remember that you're building an infrastructure piece and stability is crucial.**

## Forking example using a closure
**Since version 2.0**

In this example we're passing a closure to the fork() method. It doesn't use any existing state, and we don't need to pass in any arguments or re-run the setup() method. But if we wanted to, those options are available when using a closure the same as they are when using a callback. 

Note, though, that to use $this in a forked closure, in PHP 5.3, you cannot pass $this into a Closure's lexical scope. So you'll need to use a `$that = $this` hack, and pass `$that` to the closure in a `use($that)` clause. You can read more about this in the PHP documentation. 

    $this->fork(function(){ 
        $ftp = new Lib_Ftp;
        $ftp->open('ftp://backup/');
        $ftp->cd('/summary_data/' . date('Ymd'));
        $ftp->put(BASE_PATH . '/../summary.dat');
        $ftp->close();
        @unlink(BASE_PATH . '/../symmary.dat');
    });




## Forking example using Callbacks
**Since version 1.1**

There are several ways to define a callback in PHP, and all of them will work with the `fork()` method. Essentially, anything that [is_callable](http://us.php.net/manual/en/function.is-callable.php) will work just fine. (Note: Support for closures was added in v2.0)

### Example using a callback to an outside method

In this example we used MailChimp to send a "Congratulations" email when somebody won an auction. This is not a copy/paste, but rather a distilled real-world example. In this case, we passed a callback to a method in the `$chimp` object. 

    // Loop Interval at 1 second
    protected function execute() {
       // Load the Watcher and attach the auctions this daemon is currently responsible for
       $auction_watcher = new Auction_Watcher;
       $auction_watcher->watch( $this->auctions ); 

       // Look for auctions that are ended but not closed, and close them. 
       // We want to queue all events so we can handle them later.
       $has_queued_events = false;
       foreach($auction_watcher->auction as $auction) {
          if($auction->ended == true && $auction->closed == false) {
              $auction->close(AW_QUEUE_EVENTS);
              $has_queued_events = true;
          }    
       }

       // If any events are queued, send them out via mailchimp. 
       // This will take several seconds per notification. Run each in its own process. 
       if($has_queued_events)
       {
          $chimp = MailChimp::getInstance();
          foreach($auction_watcher->queue->find(array("type"=>"notification")) as $email) {
              $callback = array($chimp, "sendNotification");
              $params = array($email->event->id, $email->header(), $email->body());
          
              // Mailchimp will do DB queries, so we need to have a valid mysql connection in the child process. 
              // send "true" as 3rd param to have the daemon re-run the setup() method after it forks.
              $this->fork($callback, $params, true);
          }
       }
    }

### Example using a callback to a method in your daemon class. 

It's also a very common use-case to pass a method on the daemon class itself to `fork()`. It gives you the ability to call a method on your object, with all the shared state, in a parallel and non-blocking way. You could even imagine instances where sometimes a method is called in-process, and other times that same method is called in the background. 


    protected function setup() {
        // We do not need to connect to the database in the parent process -- only in child processes.
        if ($this->is_parent() == false) {
            $this->db = Mysql_Database::getInstance();
            $this->db->connect('production');
        }
    }

    // Loop Interval at 1 second
    protected function execute() {
        // every minute we want to save the execution state to the database
        if ($this->runtime() % 60 == 0) {
            $callback = array($this, "save_state");

            // Each row in $this->processed_events contains array of event_id, event_type, input_json, output_json, ip
            // Since we are calling a method on this same object, we don't need to pass the data as an argument. 
            if ($this->fork($callback, array(), true)) {

                // If fork() returns true, it means that the process was forked successfully. We have no idea if
                // the save_state() method was successful, but we know that it was, at the very least, called. 
                // It will dump its data to the log if it fails, so we can feel comfortable that the data is saved.
                // Clear our buffer:
                $this->processed_events = array();
            }
        }
    }

    protected function save_state() {
        $events = $this->processed_events;

        if(!$this->db || !$this->db->connected()) {
            throw new DB_Exception('No Database Connection');
        }

        // If the update fails, dump the data to the log so at least we have a copy of it
        if (!$this->db->insertBatch($events)) {
            $this->log('Database save_state Failed. Message: ' . $this->db->error);
            $this->log(json_encode($events));
        }
    }