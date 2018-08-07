Flow Control: http://packetlife.net/blog/2010/aug/4/tcp-windows-and-window-scaling/
Congestion Control : https://www.youtube.com/watch?v=cPLDaypKQkU

**Flow Control:** Control the sender transmission rate based on the rate at which the receiver can consume the data.

Bandwidth delay product = bandwidth * RTT  ( This determines the ideal sender window size)

**Congestion Control:** Deals with handling congestion at the router. Imagine multiple clients pumping data a high speed in a router. The output speed from router could be limited. This might result in loss of packets, resulting in congestion control to kick in at the sender.
TCP Congestions control does  Additive Increase, Divisive decrease of Congestion Window size.


_1) Slow Start:_Increase exponential until we hit SlowStart Threshold. Slow start usually after Connection Start or timeout(packet timeout).
_2) Congestion avoidance:_ Increase linearly. Normal operation. Congestion Window size += 1 MSS/Congestion Window size
_3) Fast Recovery: _  If 3 Duplicate Acks are received we go into Fast Recovery. If ACK is received we go to Congestion Avoidance. If Timeout is received we go to Slow Start.

At packet Timeout - Cut Congestion window to 1 MSS(Max Segment size)ie go to slow start. SlowStart threshold changes to half the congestion widow size at the time of the timeout.




TCP window size = min(congestionWindowSize,Receive Window size)