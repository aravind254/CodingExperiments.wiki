http://highscalability.com/blog/2016/4/20/how-twitter-handles-3000-images-per-second.html


1) Clients are first routed to CDN. If the information is available in cache its readily server to the user. If needed they contact the origin Server( maintained by the service owner, in this case Twitter)


2) Segmented resumable uploads. 
For the entire upload of a image session assign an ID. Also split the images into smaller chunks and use this ID to send them. Now even if the data upload fails in between, it can be resumed from where it left off.
This is especially helpful in case of poor networks.

3) Have TTL associated with Variants of images on BlobStore. This can save a lot of space and money.
BlobStore is a Key-Value store that allows to store static content like images, videos etc.
