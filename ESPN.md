http://highscalability.com/blog/2013/11/4/espns-architecture-at-scale-operating-at-100000-duh-nuh-nuhs.html

**Key Points**
1) Multiple web Application servers/DBs for different sports. 
2) For frequently updated data like live scores, push updates out to Application Server and caches, instead of letting the queries from users hit the DBs.
3) MySQL DB is used by ESPN.

