You may want to run certain types of tasks in parallel by spawning a child process. This is quite easy to do. Before examples, though, a word of caution: 

Forking is an advanced feature of the Daemon and there is no built-in mechanisms to manage or clean-up child processes. This library allows us to rapidly create stable daemons in our production systems by abstracting away the complexity, including the primary while() loop. A trade-off is that execute(), in a PHP-Daemon, is blocking. You can set the loop iteration interval to 0.5 (half a second) but if your execute() method take 5 seconds to complete, the next execute() will not be called until that first, 5-second-long call is returned. Doing it any other way makes Daemons that are far more brittle and need to have a lot of code to ensure that these multiple simultaneous instances aren't stepping on each other. 

**By forking, you are venturing into that dangerous territory. Do so at your own risk. Remember that you're building an infrastructure piece and stability is crucial.**

That said, he's an example. We used MailChimp to send a "Congratulations" email when somebody won an auction: 

    protected function execute() {
       $auction_watcher = new Auction_Watcher;
       $auction_watcher->watch( $this->auctions ); 

       $has_queued_events = false;
       foreach($auction_watcher->auction as $auction) {
          if($auction->ended == true && $auction->closed == false) {
              $auction->close(AW_QUEUE_EVENTS);
              $has-queued_events = true;
          }    
       }

        if($has_queued_events)
        {
           $chimp = MailChimp::getInstance();
           $status = array();
           $status_row = array("event_id" => null, "status" => null);
           foreach($auction_watcher->queue->find(array("type"=>"notification")) as $email) {
               $callback = array($chimp, "sendNotification");
               $params = array($email->event->id, $email->header(), $email->body());
           
               // Mailchimp will do DB queries, so we need to have a valid mysql connection in the child process. 
               // send "true" as 3rd param to have the daemon re-run the setup() method after it forks.
               $tmp = $status_row;
               $tmp ["status"] = $this->fork($callback, $params, true);
               $tmp ["event_id"] = $email->event->id;
               $status[] = $tmp;
           }
        }
    }

