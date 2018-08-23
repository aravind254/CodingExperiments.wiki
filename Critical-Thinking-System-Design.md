1) User Location
2) Data Analytics/Performance Monitoring for the system we are designing
3) Memory(RAM)/Disk Storage/QPS/Bandwidth
4) Malicious attack or overloading caused by one user(URL Service for example)
5) Access Pattern for the website (Read/Write heavy?)
6) Mobile Application/Web Application?
7) Sending Notification to mobile users might be expensive due to cellular data, be mindful of this.


Data Partioning : Range Based Partioning or Hash Based Partioning ( Improved using consistency hashing)


**Design Goals**: 
1)Consistency 
2) Availability 
3) Latency 
4) Reliability(For example uploaded photos should never be lost) 
5) Access Pattern(Read or Write heavy? What should it be optimized for ? For example Twitter/Instagram are ready heavy and should be optimized for Read)

