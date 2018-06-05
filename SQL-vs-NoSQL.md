NoSQL vs SQL (Google IO: https://www.youtube.com/watch?v=rRoy6I4gKWU)

Queries SQL provides more flexibility here to query anything and everything in your data.( Aggregations are very easy). Complex joins are possible and noSQL doesn't offer this. NoSQL has query capability but many not be as flexible as SQL. ( MapReduce can be used to achieve something similar to Aggregations.

Transactions SQL is great when you want to do transactions across the entire data set and offers maximum flexibility. NoSQL also offers transactions, but the data that will be used for transaction must be known apriori and also there might be limitations on the amount of data that you perform transactions on.

Consistency SQL typically has a master who is responsible for the writes and asynchronously replicates this info to multiple slaves for reads. But the issue here is that multiple writes can be queued and if master crashes this info might be lost. In CloudSQL this problem was solved by synchronously replicating the writes to multiple servers.i.e replicate before responding write success to clients.

NoSQL does provide consistency, but since it doesn't guarantee the consistency throughout its dataset. Likely provides consistency over a limited dataset.

Scalability SQL - 10 to 100 QPS( Queries per second) NoSQL - 1000s QPS NoSQL looks more scalable.

Setup/Management NoSQL is easier and doesn't require configuration.

Schema In SQL schema needs to be present before we populate data. To add a column to a table it will lock the table to update every row with that column. ( This is because the rows are tightly packed and hence to insert the column the information needs to be copied over to a different place and column can be added here). But there are ways to workaround this issue to make online schema changes i.e without locking the DB.

In NoSQL no schema is required. If new field needs to be added then it can be just added and backfill can be used to update all the old data where the new field.

File Sharing applications ( For example DropBox) if SQL was used to create this services then there might be 3 tables,

Users ( user_id, name) Files( file_id,owner_id,name) ACL( file_id,user_id,permission)

Show me all the files I have access to.
Atomically transfer ownership from one user to another user.
1,2 works ok as long as all the data is in the same machine. If the data is large and had to be split across different machines, then doing 2) atomically would be really difficult. So in this case NoSQL( datastore) would be better.

In No SQL case it will look like this and 1,2 can be easily performed.

User1 --> File1 --> ACL1, ACL2 File2 --> ACL3

Craigs list example

CloudSQL to use all active listing ( in memory in same machine and would be very fast). Also this would be helpful since you can run complex aggregation and other queries. Once a listing is old you can move this to DataStore ( Archives)