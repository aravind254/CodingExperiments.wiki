 ****Introduction to NoSQL**** https://www.youtube.com/watch?v=qI_g07C_Q5I

NoSQL databases are classified based on their data models. 
Here are the 4 broad classifications,

1) Key Value(Redis, Riak)
2) Graph ( Neo4j)
3) Column Family ( Cassandra, Apache HBase)
4) Document( Couch DB, Mongo DB, Raven DB)


# Aggregate based ( Aggregate is the key logical piece of info based on which data is split)
## **Key Value**
Key is used to lookup the value. The value is opaque, but could be tagged with meta data to help with searches.

## **Document**

These are JSON like documents. They also typically have Ids, but the data they store is transparent. 
So technically you should be able to query with more flexibility based on data.

## **Column Family**

Each row has multiple column family. Easier to visualize with a picture.


# **Not Aggregate based**

## **Graph**

Graph breaks down the data into small chunks that have Graph like relationship and thus provides the ability to run complex queries based on relationships.

# **Why NoSQL scales?**
* Because the data stored is based on Aggregate(i.e a object that stores data based on some grouping), each aggregate( or object) can be stored on a different machine. Wheres on SQL since there are multiple tables and each table has a partial info, all these tables needs to be joined to get the info needed. If these tables are split across machines it can be difficult to join them back.

* But one thing to note is that if the aggregate type changes  or new aggregate type is needed( for example from order_id to Product (each order can have a different product)) then this requires some work to recompute the data based on product aggregate using mapReduce feature offered by NoSQL.

# Consistency vs availability

CAP theorem - > When network partitioning happens ( i.e network disconnect which happens a lot with distributed systems ) then you need to choose between consistency and Availability.

Consistency can be viewed as 1) logical 2) Replication.

For logical it can happen on Relational database as wells as NoSQL. It has to be dealt with.
Say 2 people are trying to update the same counter in the database. Now to do this right, when the first person, second person reads the counter both of them get Version number say V1. Now when the first person updates the counter he also updates the version number to V2. Now when the second person tries to update the counter he would see that there is a mismatch in Version number and now conflict resolution needs to be done.

For replication here is an example,
Say 2 people from diff Continents are trying to a book the same room at same time. They both talk to a different server(local server in that location) and server talks to different replica of the DB.
Now since two people are tying to book the same room, there needs to be coordination between the 2 servers and only person should be able to book the room. This happens as long as the two servers can talk to each other.
Now if the 2 servers cannot talk to each other, then there is a choice of consistency vs availability.
If you  choose consistency, then you have to reject both users since the servers cannot talk to each other and there is no way to guarantee consistency. 
If you choose availability, then both users will end up booking the same room.  
Now this choice is very much dependent on the business and the use case. There could be use cases where consistency is chosen over availability and others were availability wins. 
 







