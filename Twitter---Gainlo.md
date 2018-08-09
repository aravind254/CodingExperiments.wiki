# Gainlo links:
http://blog.gainlo.co/index.php/2016/02/17/system-design-interview-question-how-to-design-twitter-part-1/ http://blog.gainlo.co/index.php/2016/02/24/system-design-interview-question-how-to-design-twitter-part-2/

**HighScalbility links:**
http://highscalability.com/blog/2013/7/8/the-architecture-twitter-uses-to-deal-with-150m-active-users.html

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

User TimeLine:  Tweets sent by the user
Home TimeLine:  Tweets of the people followed by me.
