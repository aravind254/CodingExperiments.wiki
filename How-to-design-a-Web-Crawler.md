Gainlo link : http://blog.gainlo.co/index.php/2016/06/29/build-web-crawler/

**Features:**
1) Crawl a given URL Pool. (how to identify the initial Pool of URLs?)
2) Parse the HTML page result from a URL.
3) Add new URLs to the URL Pool.
4) Index the HTML data to enable easy retrieval. (Can happen in offline pipeline)
5) Throttle the frequency of visiting URLs.
6) Avoid unintentionally visiting the same URL repeatedly.
7) Avoid Infinite Loop as URLs often contain links to each other.
8) Criteria for Crawling a URL?

**Estimation:**
Just plugging in some numbers here to get a feel for how much storage is needed and time available to crawl a URL.
If there are unrealistic, we can adjust them to get a more realistic estimate.

_Storage:_
Number of new URLs crawled per day      =  10 Million URLs
Number of new URLS crawled per year     =  365 Million URLs
Number of new URLS crawled in 10 years  =  3.65 Billion URLs
Indexing and storing data per URL  - 100 MB

Storage needed for indexing/storing 3.65 Billion URLS in 10 years = 100 * 10^6 * 3.65 * 10^9 = 365 Peta Bytes ( 10^15)

_Time taken to Crawl a URL:_
Time to crawl one URL in seconds = (24*60*60/(10 * 10 ^6)) = 86400 * 10^-7 = 8640 * 10^-6 = 8640 micro seconds.

**Design Goals:**
1) Latency - Lower the better as we want any changes to URL or addition of new URLS to be crawled/indexed ASAP.
2) Consistency - If a server has fresher results of a URL compared to another one, that should be ok. As long as eventual consistency is guaranteed.
3) Availability - Highly available system increases the speed at which we crawl websites.

**High Level Design:**
_APIs:_

_Message Flow:_


**Deep Dive:**

1) Bloom Filter
2) Avoiding Infinite Loops
3) Frequency of Crawling
4) Scalability
5) DNS lookup bottleneck