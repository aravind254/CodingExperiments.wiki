# Gainlo links:
http://blog.gainlo.co/index.php/2016/02/17/system-design-interview-question-how-to-design-twitter-part-1/ http://blog.gainlo.co/index.php/2016/02/24/system-design-interview-question-how-to-design-twitter-part-2/

**HighScalbility links:**
http://highscalability.com/blog/2013/7/8/the-architecture-twitter-uses-to-deal-with-150m-active-users.html
https://www.infoq.com/presentations/Twitter-Timeline-Scalability

# Few Qs to think about:
1) When users followed a lot of people, fetching and rendering all their feeds can be costly. How to improve this?
2) How to detect fake users?
3) How to order feeds?
4) How to implement the @ feature and retweet feature?
5) How to list Trending Topics? (High Freq Tweets in the past N Hours, Ranking these could be based on other factors like retweets, likes, popularity of the author etc)
6) Who to Follow? (Could be celebrities, Followers of Followers etc)
7) How to design Moments? ( Categorize tweets/Articles into sports/politics etc. Next rank these)
8) How to design Search feature in Twitter? (Indexing,Ranking,Retrieval)\
9) Random ID generator to provide Unique Ids to users in a distributed system(http://blog.gainlo.co/index.php/2016/06/07/random-id-generator/)


Features:

User TimeLine:  Tweets sent by the user.
Home TimeLine:  Tweets of the people followed by me.
Targeted TimeLine:  User requesting data going to Twitter.com ( a REST API call) (Pull based)
Query Timeline: Search (Pull based)

Push based:
If you open a socket to Twitter, twitter can push Tweets out as they come in.


**Fanout High Level Architecture:**

1) Celebrity Tweets. Tweet  ID is generated and Tweet is inserted in the Redis.
2) Fanout Daemon queries SocialGraph(Figuers out all Followers)
3) TweetId is Updated for all the active followers in the Redis cluster. 

Fanout's can be really slow for people with millions of followers, so not fanning out for these users and instead we can add these to the homefimeline of the followers when they try to check twitter. 


The User timeline is the only think that is stored in the Disk.
The Home timeline is only kept in the Redis. Only active users( users who have been active using Twitter with the past 30 days) are kept in the Redis. Per User only 800 tweets(in the hometimelime) are kept in the Redis.
If a user is not active then his homefimeline falls out of the Redis. If that user logs back in then, the reconstruction needs to happen by querying the disk for the tweets of everyone he/she follows.




Twitter is mainly a consumption mechanism: 300K read queries per sec.  
Only 6000 Write request per sec.





