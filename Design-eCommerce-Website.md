Gainlo : http://blog.gainlo.co/index.php/2016/08/22/design-ecommerce-website-part/

**Features**
> 1) Product List - Y
> 2) Add/Remove products from the Cart - Y
> 3) User Profile Information - Y
> 4) Secure Payment - N
> 5) Produce Rating/Reviews - Y
> 6) Product Recommendation System( Basic version) - Y
> 7) Product Search - Y
> 8) List of Orders - Y

**Estimation**
Storage:
> * User Info storage:
> Number of new users per day : 10000
> Per User Data : 1 MB
> Data storage per day  : 10000 MB
> Data storage for 10 years: 10000 MB * 365 * 10 = 365 * 10^5  * 10 ^6 Bytes = 36.5 TB
> Total users at the end of 10 years: 36.5 Million

> * Product Info storage:
> Number of New Products per day  : 1000
> Per product Data : 10 MB
> Data storage per day : 10000 MB
> Data storage for 10 years: 10000 MB * 365 * 10 = 365 * 10^5  * 10 ^6 Bytes = 36.5 TB

QPS:
> Lets say 50% of the total users can be active at the same time. 
> Total users active at the same time = 17 Million
> Lets start with trying to support 17M Queries per sec. 
> Per Query time = 1/(17 * 10^6) = 5.88 * 10^-8  seconds = 0.59 ns

**Design Goals**
> 1) Latency : This is critical to provide a good user experience with shopping
> 2) Consistency : Consistency is extremely critical when it comes to eCommerce Website. We don't want to charge the customer's card twice for example or we don't want to bill the customer but not ship the product.
> 3) Availability : Availability is important, but if a choice needs to be made between Consistency and availability, consistency should be given priority. This is debatable not being available means loss of revenue.
So this is a business decision.

**High Level Design**
* APIs
> 1) ProductResult Search(user_id,searchString)
> 2) CartResult AddToCart(user_id, product_id,Quantity)
> 3) CartResult RemoveFromCart(user_id, product_id,Quantity)
> 4) checkOutResult Checkout(user_id,card_id)
> 5) CardResult SubmitCardDetails(user_id,encryptedCardInfo);
> 6) CardResult UpdateCardDetails(user_id,card_id, encryptedCardInfo);
> 7) CardResult DeleteCardDetails(user_id,card_id);

* Message Flow:
> Client->LB->AppServer->Cache->DB

**Deep Dive**
* **Application Server:**
> Fault Tolerance:
> LB could be done using consistency hashing to distribute the load evenly and also give the benefit of adding/removing Application server.
> Client->LB->AppServer->Cache->DB

* **Database:**
* Sharding Needed? Yes. We can talk about Sharing scheme etc.
* NoSQL vs SQL?
>    * There are lot of relationships. From this perspective MySQL is better
>      UserId->Products bought,Product-> Similar Product, Product->Company, UserId->Card Details.
>    * There is lot of data, so sharing is needed. Running joins across machines could be difficult with MySQL.From this perspective NoSQL is better.
>   * Given we want the latency to be as low as possible, it would be beneficial to store all the data we need in the same place. So NoSQL database might be better for this. Also joins on SQL across machine can have high latency.
>   * Lets take Products as example. There could be 100s of product and a number of columns could be needed to describe each product. For example Laptop might need a different set of columns to describe it and a Book might need a completely different set of columns to describe it. So if we store info in MySQL this could be lead to 100s or even 1000s of column. Why not use one table per category? This then introduces complexity of maintaining & joining multiple tables to get our results. 
NoSQL is great for this. NoSQL is more like a row of JSON object. So the columns are not fixed.
A row containing Laptop could have completely different set of columns/attributes and another row could contain books and its attributes. All of this could be in same table.

>    * Lets go with NoSQL for this example. But Can we not have denormalized SQL to avoid Joins and improve with latency?
>    * Given that we have Consistency as one of the design goals, we can design a Highly consistent database. This can be done using Consistency hashing with W+R>P. This requirement guarantees that we read the latest info that was written to the DB.
>     W-> Number of successful writes from different nodes before considering writes as successful
>     R-> Number of successful reads from different nodes before considering read as successful.
>     P-> Number of nodes in the pool of nodes, responsible for the data.


* Database Schema?
  > On SQL DB, We would potentially have the following Tables.

>  1) User Info Table
>  2) Product Info Table (Can include category of the product, Company of the product)
>  3) User-Product Table
>  4) Product - Product table (Similar products Relationship)
>  5) Company Info Table
>  6) Product - Company Table
>  7) Order Table


>  On NOSQL, we will have data stored based on the Queries to ensure low latency
>  1) Search(productPrefix)   
>  Product Prefix --> a) All the product that match this prefix b) A list of similar products that could be used for  recommendation.
>  2) User_Id & all the Card_id can be together to be used for Payment
>  ???
>  ???

* **Cache:**
When User searches for product all the similar products can also be cached. So subsequent queries will be faster
If needed we can talk about Cache policy, Type of cache etc

**Concurrency**
* Pessimistic Concurrency Control(PCC): Lock table for every update. Very costly and slow. 
* Optimistic Concurrency Control(OCC) : Check state in table before updating. If state is different from what it was when it was read earlier, roll back and repeat operation. Now again try to update.

* For a company like Amazon. has 1000s of products, its unlikely that the same product would be ordered by different users at the same time. So limited concurrency issues for products.
If there are huge number of conflicts that PCC might be better. As in OCC there will be lot of rollbacks and this could be expensive.

**Consistency Vs Availability:**
To increase availability data is replicated across different servers. 
Lets say 2 people try to buy the same book and end up with 2 different servers. Now if the 2 servers are unable to talk to each other, then if availability is chosen over consistency then both of them will end up buying the same book.
What are the ways to resolve this conflict?? One way is to reach out to user to explain the issue or reach out to the company to fill this order for book. Are there better ways to solve this?

Eventual consistency: Eventually the system will have consistent data.



























