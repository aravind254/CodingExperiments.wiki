From Neha Video on Scalabity/Sharding on YouTube: 
https://www.youtube.com/watch?v=p3ytSdUQZzA


Persistence/Storage

Key questions to ask yourself?
1) MySQL vs NoSQL? Depends on what is the Application requirement?

2) Data storage is it read optimized or write optimized?

MongoDB is not optimized for write. Only on person can be writing at a time. Changed recently to one write per DB at a time. In general concurrent writes are not allowed and this will result in high latency for writes.

3) Size of data? Does the data fit in memory or not.
Is it a permanent store or is it a copy?

REDIS is in memory database. it requires 2 times the data size.
REDIS does persist to disk, by taking snapshot every so often. It achieves this by forking a process to copy memory from one process to another. This results in 2 times the data size.

4) Application Requirements: What can you tolerate? 

a)  Performance ie Latency tolerance?
b)  Durability i.e data loss tolerance?  When a server crashes data may be lost if not written to disk. 
c)  Consistency  tolerance? ie weird behavior tolerance
d) Availability ie Downtime tolerance? 
For example lets say u need to update your application can you take down your website while doing this? If you need your website to be up all the time then this will affect your choice for storage.


- MySQL has overhead but gives flexibility in how you query
- Key Based query has limitation in how you can query, as you can only use the key that you used to insert. If this needs to be changed then you have to redo your whole database.

-   Safety is slow  ( ie durability, Consistency)
Consistency -   Transactions are needed for consistency, but this is slow.
Durability - persisting to disk increases latency. Server does fSync before confirming to client that his data has been saved. This would guarantee that data is saved.
REDIS is not a  durable data store. It occasionally snapshot to disk, but is not reliable. So should only be used as a cache

How do handle deletions to data???
- Be aware of the laws of the country ? For instance Europe is much stricter than US.
- You need to make sure data is deleted everywhere and there are no copies sitting around.


Scaling

- You can scale any data store
- 3 ways to think about scaling
 a) Replication(think about who is the master, who is the slave in the replica)
 b) Cache, for example memcached. Downside is we need to think about how stale the data is ? What should be the expiration timer? How should the consistency be, since its a copy of original data? There are also caches on client.
What you want to cache and where you want to cache?
c) Sharding i.e data across many databases. How are you going to shard date? W


 c)   We could use multiple types of data store like,
 memcached  for static non changing data
 REDIS for inmemory cache
 Transaction based database to take care of critical stuff like credit card billing etc.




Excellent Article on System Design Approach:
https://www.hiredintech.com/classrooms/system-design/lesson/60

Excellent Basic video by Harvard prof on scalability:
https://www.youtube.com/watch?v=-W9F__D3oY4&list=PLmhRNZyYVpDmLpaVQm3mK5PY5KB_4hLjE&index=10


Jargons
1) RabbitMq - Open Source Message Broker ( Uses pub/sub model)
https://www.cloudamqp.com/blog/2015-05-18-part1-rabbitmq-for-beginners-what-is-rabbitmq.html
2) Cassandra - Database
3) pub/sub model - Publish Subscribe message passing model.
4) MicroServices - Its a Software development technique that structures an application as a collection of lossely  coupled services ( a collection of processes working together and talkig over HTTP)
6) Hadoop  

7) Splunk

8) Apache Kafka
9) Apache ZooKeeper



10) Elastic search cluster
Elasticsearch is a popular open source search server that is used for real-time distributed search and analysis of data. When used for anything other than development, Elasticsearch should be deployed across multiple servers as a cluster, for the best performance, stability, and scalability.

11) Real-Time Messaging Protocol (RTMP) was initially a proprietary protocol developed by Macromedia for streaming audio, video and data over the Internet

12)  MPEG-DASH (Dynamic Adaptive Streaming over HTTP).

13) Thundering herd problem

14) PoP - Points of Presence
An Internet point of presence typically houses servers, routers, network switches, multiplexers, and other network interface equipment. It is typically located in a data center. 

15) HTTP Proxy


High Scalabililty Articles 
1) http://highscalability.com/blog/2017/10/23/one-model-at-a-time-integrating-and-running-deep-learning-mo.html
.Lessons learned:
a) If Strict response time requirements are needed then  using a message queue may not be good enough especially if there are limited consumers. So GateKeeping might be critical to guarantee response time to users
(Gatekeeping is simply limiting the number of outstanding requests) If outstanding request increase beyond a certain threshold then simply return HTTP error code 429 to the user ( too many requests). This can then be used to retry and in turn reroute to a different server possible having less outstanding requests.
b) Consider Batching work together to increase productivity.


2) http://highscalability.com/blog/2016/10/12/lessons-learned-from-scaling-uber-to-2000-engineers-1000-ser.html
Lessons learned:
a) Having a number of micro services has advantages and disadvantages
Adv:
Extremely modular design.
Enables rapid development/deployment by independent teams
Helps avoid having to talk to people and work with them. Instead just write your own MicroService. This can be a benefit as well as a disadvantage, as you can use this to avoid fixing problems and instead create more micro services.

Disadv:
- Increase of RPC due to the communication that needs to happen these MicroServices
-Increased communication over HTTP  results in lot of coordination that is needed to run these micro services.
-The system becomes a huge distributed system and has its own challenges
- Understanding the system as a whole becomes difficult as its functionality is split across multiple microservices
- Each time might choose to use a different language to create services and this can cause culture issues. Also makes it difficult to move people around due to difference in expertise.

b) Load Testing in production during off hours. This can be challenging and need to make sure all MicroServices are aware that this is a testing session to avoid corrupting the metrics that services might have.

c) Failure Testing is critical. i.e killing micro services at random times and looking at how it recovers etc

d) Uber has  Large number of git repos ( ~8000). This is getting tricky as it becomes difficult to browse, manage code.


Good Article on sharding:
http://highscalability.com/blog/2009/8/6/an-unorthodox-approach-to-database-design-the-coming-of-the.html


NoSQL vs SQL (Google IO: https://www.youtube.com/watch?v=rRoy6I4gKWU)

Queries
SQL provides more flexibility here to query anything and everything in your data.( Aggregations are very easy). Complex joins are possible and noSQL doesn't offer this.
NoSQL has query capability but many not be as flexible as SQL. ( MapReduce can be used to achieve something similar to Aggregations.

Transactions
SQL is great when you want to do transactions across the entire data set and offers maximum flexibility.
NoSQL also offers transactions, but the data that will be used for transaction must be known apriori and also there might be limitations on the amount of data that you perform transactions on.

Consistency
SQL typically has a master who is responsible for the writes and asynchronously replicates this info to multiple slaves for reads.
But the issue here is that multiple writes can be queued and if master crashes this info might be lost.
In CloudSQL this problem was solved by synchronously replicating the writes to multiple servers.i.e replicate before responding write success to clients.

NoSQL does provide consistency, but since it doesn't guarantee the consistency throughout its dataset. Likely provides consistency over a limited dataset.

Scalability 
SQL - 10 to 100 QPS( Queries per second)
NoSQL - 1000s QPS
NoSQL looks more scalable.

Setup/Management
NoSQL is easier and doesn't require configuration.

Schema
In SQL schema needs to be present before we populate data. To add a column to a table it will lock the table to update every row with that column. ( This is because the rows are tightly packed and hence to insert the column the information needs to be copied over to a different place and column can be added here). But there are ways to workaround this issue to make online schema changes i.e without locking the DB.

In NoSQL no schema is required. If new field needs to be added then it can be just added and backfill can be used to update all the old data where the new field.

File Sharing applications ( For example DropBox) if SQL was used to create this services then there might be 3 tables,

Users ( user_id, name)
Files( file_id,owner_id,name)
ACL( file_id,user_id,permission)

1) Show me all the files I have access to. 
2) Atomically transfer ownership from one user to another user.

1,2 works ok as long as all the data is in the same machine. If the data is large and had to be split across different machines, then doing 2) atomically would be really difficult. So in this case NoSQL( datastore) would be better.

In No SQL case it will look like this and 1,2 can be easily performed.

User1 --> File1 --> ACL1, ACL2 
                File2 -->  ACL3


Craigs list example

CloudSQL to use all active listing  ( in memory in same machine and would be very fast). Also this would be helpful since you can run complex aggregation and other queries.
Once a listing is old you can move this to DataStore ( Archives)


****Introduction to NoSQL****
https://www.youtube.com/watch?v=qI_g07C_Q5I



























