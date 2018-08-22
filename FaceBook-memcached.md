**TCP connection**
A) memcached server had to maintain thousands of TCP connection to diff app server.
This was taking up a lot of memory.  
Two ways to solve this.
1) UDP. Memory usage goes down with UDP. 
2) Have memcache client that maintains one connection from a web server to the memcache server. Instead of every thread in the Web server having its own connection with the Memcached.

B) If TCP packets are dropped, then TCP doesn't retransmit for 250 ms. UDP can be used to get around this as well.