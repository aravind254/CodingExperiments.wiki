http://highscalability.com/blog/2016/10/12/lessons-learned-from-scaling-uber-to-2000-engineers-1000-ser.html 


Lessons learned: 

a) Having a number of micro services has advantages and disadvantages Adv: Extremely modular design. Enables rapid development/deployment by independent teams Helps avoid having to talk to people and work with them. Instead just write your own MicroService. This can be a benefit as well as a disadvantage, as you can use this to avoid fixing problems and instead create more micro services.

Disadv:

Increase of RPC due to the communication that needs to happen these MicroServices -Increased communication over HTTP results in lot of coordination that is needed to run these micro services. -The system becomes a huge distributed system and has its own challenges
Understanding the system as a whole becomes difficult as its functionality is split across multiple microservices
Each time might choose to use a different language to create services and this can cause culture issues. Also makes it difficult to move people around due to difference in expertise.


b) Load Testing in production during off hours. This can be challenging and need to make sure all MicroServices are aware that this is a testing session to avoid corrupting the metrics that services might have.

c) Failure Testing is critical. i.e killing micro services at random times and looking at how it recovers etc

d) Uber has Large number of git repos ( ~8000). This is getting tricky as it becomes difficult to browse, manage code.