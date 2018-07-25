http://highscalability.com/blog/2016/4/20/how-twitter-handles-3000-images-per-second.html


1) Segmented resumable uploads. 
For the entire upload of a image session assign an ID. Also split the images into smaller chunks and use this ID to send them. Now even if the data upload fails in between, it can be resumed from where it left off.
This is especially helpful in case of poor networks.

2) Have TTL associated with Variants of images on BlobStore. This can save a lot of space and money.

