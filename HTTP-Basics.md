http://www.ntu.edu.sg/home/ehchua/programming/webprogramming/http_basics.html

1) Key Request Types: GET,HEAD,PUT,POST,DELETE
2) a) Client can request for the TCP connection to be Kept Alive, using "Connection:KeepAlive". 
In the HTTP Response Server would come back with the Max Timeout for which the TCP connection can persist and the max number of requests that can be served during this time.
a) Client can request for the TCP connection to be closed after HTTP response is server by using "Connection:Close"
