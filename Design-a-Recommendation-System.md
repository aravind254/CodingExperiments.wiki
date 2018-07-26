Gainlo link: http://blog.gainlo.co/index.php/2016/05/24/design-a-recommendation-system/

**Thinks to think about:**
1) Collaborative filtering 
a) User based Collaborative filtering (User A and User B bought/liked an item, so they are similar. So recommend another item User B bought to user A)
b) Item based collaborative filering ( User A bought X, recommend other items bought by users who bought item X or items similar to X)

2) Key things to consider for recommending videos(taking youtube example),

Explicit inputs:
 a) Videos liked by the user
 b) Videos  watched by the user.
 c) Channels subscribed by the user.
 d) Video title/category etc.
 e) Freshness of the videos.
 f) Popularity of a video/channel(likes/shares/comments/subscription).

Implicit inputs: (more important for interviews)
 a)  If a video was watched only partially this could be a negative sign.
 b)  Given a list of recommended videos, if a user clicks one over the other then this could be a sign and could be feedback to the recommendation system.

Infrastructure: System can be split into online/offline.
a) Offline pipeline can create a list of similar videos based on title, author, likes etc or based on collaborative filtering etc
b) When user goes online, the data can be fetched from Offline pipeline. This data can then be filtered based on users recent action like videos watches recently.





