Gainlo link : http://blog.gainlo.co/index.php/2016/05/03/how-to-design-a-trending-algorithm-for-twitter/

**# # Here are some attributes that could be used for designing the trending algo,**
1) How the frequency of #hashTag or a term spiked(recent tweets/totalVolume) in the past few hours? Only caculate these for terms that meet a minimum volume threshold.
2) Is this Tweet by a celebrity/Influencer? If yes give more weightage
3) Personalize the trending topics based on commonality between the user, his followers, people he follows, tweets he has liked in the past.
4) Give weights based on recency of the tweet.

Infra:
There could be a offline pipeline to constantly run the trending algo across twitters data. When the user opens twitter we can serve this data readily.




