http://highscalability.com/blog/2016/6/27/how-facebook-live-streams-to-800000-simultaneous-viewers.html
https://code.fb.com/networking-traffic/networking-scale-may-2016-recap/

1) Live video is split into 1 sec segments using protocols like HLS, MPEG-DASH
2) Use PoP with Cache to handle the Thundering herd Problem ( i.e not overload the DataCenter with high volume of requests)
3) a) PoP can still get huge volume of same requests and can flood datacenter if not present in PoP cache.
This can be solved by combining these  requests and sending only one of them to data center. Send this 1 sec of video stream to all the requesting clients.
b) PoP can still be overloaded due to huge spike in requests(Thundering herd) and to handle this load prediction needs to be done.

4) Adaptive Bit rate can be used by the client to upload/transmit live video depending on the available bandwidth and channel conditions.

