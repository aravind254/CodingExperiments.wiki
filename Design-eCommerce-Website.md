Gainlo : http://blog.gainlo.co/index.php/2016/08/22/design-ecommerce-website-part/

**Features**
> 1) Product List - Y
> 2) Add/Remove products from the Cart - Y
> 3) User Profile Information - Y
> 4) Secure Payment - N
> 5) Produce Rating/Reviews - Y
> 6) Product Recommendation System( Basic version) - Y
> 7) Product Search - Y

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
> 3) Availability : Availability is important, but if a choice needs to be made between Consistency and availability, consistency should be given priority.

**High Level Design**
* APIs
> 1) ProductResult Search(user_id,searchString)
> 2) CartResult AddToCart(user_id, product_id,Quantity)
> 3) CartResult RemoveFromCart(user_id, product_id,Quantity)
> 4) checkOutResult Checkout(user_id)
> 5) CardResult SubmitCardDetails(user_id,encryptedCardInfo);
> 6) CardResult UpdateCardDetails(user_id,card_id, encryptedCardInfo);

* Message Flow:
> Client->LB->AppServer->Cache->DB

**Deep Dive**
Application Server:
> Fault Tolerance:
> LB could be done using consistency hashing to distribute the load evenly and also give the benefit of adding/removing Application server.
> Client->LB->AppServer->Cache->DB






