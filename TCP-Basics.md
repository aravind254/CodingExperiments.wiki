Flow Control: http://packetlife.net/blog/2010/aug/4/tcp-windows-and-window-scaling/
Congestion Control : https://www.youtube.com/watch?v=cPLDaypKQkU

**Flow Control:** Control the sender transmission rate based on the rate at which the receiver can consume the data.

Bandwidth delay product = bandwidth * RTT  ( This determines the ideal sender window size)

**Congestion Control:** Deals with handling congestion at the router. Imagine multiple clients pumping data a high speed in a router. The output speed from router could be limited. This might result in loss of packets, resulting in congestion control to kick in at the sender.

TCP window size = min(congestionWindowSize,Receive Window size)