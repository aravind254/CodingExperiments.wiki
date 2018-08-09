Scalability Link : http://highscalability.com/blog/2011/12/6/instagram-architecture-14-million-users-terabytes-of-photos.html

**Features:**
1) Follow Other users 
2) Share pictures/Videos with Followers.
3) Ability to comment/like pictures in a users feed.
4) Explore different categories (sports/news/entertainment etc) and a) find channels to follow or b) just watch vides/pictures.
5) Random ID generator to provide Unique Ids to users in a distributed system(http://blog.gainlo.co/index.php/2016/06/07/random-id-generator/)


BottleNecks:
1) Users who follow many others users. 
2) User who have a lot of followers. 
Both these cases puts a lot of load on the system and needs to be addressed.

**Estimation:**

**Design Goals:**

**High Level Design:**

**Deep Dive:**