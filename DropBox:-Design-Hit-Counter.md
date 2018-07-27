Gainlo: http://blog.gainlo.co/index.php/2016/09/12/dropbox-interview-design-hit-counter/

1) map<timestamp,vector<visitors>>. When the current time - earliest time in map > 60 seconds, start removing visitors older than 1 minute. Also keep track of number of visitors.
2) Space Complexity can be improved by keeping track of visitors for the past 1 second and having 60 slots.Also Since the Q doesn't ask for keeping track of the visitors, but only intends to keep track of number of visitors this can modified.
Have a counter and keep incrementing it for 1 second. once 1 second is up move this counter value to vector<slots>. Reset the counter and start counting again.

3) When concurrent requests are coming in then we might to have to lock the container to increment.
4) In a distributed system, each application server can have its own counter. When visitors for the past 1 minute is needed, info can be gathered from all the different servers.




