https://www.youtube.com/watch?v=w5WVu624fY8

**Key Points:**
1) CDNs handle the popular content and they server out of memory
2) Long tailed content(views <100) are served from Youtube servers. These have a random access of different videos and caching all of them in memory may not be feasible. This results in Random disk seeks ( SATA Tweaks) ( Due to randomness in the  access for long tailed content)
3) Thumbnails are interesting as any YouTube page has huge number of Thumbnails. For example if you search something then huge list of videos are shown i.e a lot of thumbnails. So Number of Req per second is high.
4) MySQL DB is used to store user info, video info. Videos are stored in CDN/cache. ( This is in 2007, this may no be MySQL anymore)
5) Sharding is done by user. Shards can become imbalanced as one user can be a power user, so we should be able to move users from one shard to another arbitrarily.
6) One Master multiple client replicas are used. Replicas lag the master.
7) Search in YouTube
8) Personalized recommendation based on what the users have watched.
9) Videos might have to be removed, if there is some copyright violation.
