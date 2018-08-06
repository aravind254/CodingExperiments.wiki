Gainlo link: http://blog.gainlo.co/index.php/2016/03/22/system-design-interview-question-how-to-design-google-docs/

**Features:**
1) Store documents.
2) Share documents with other users with different permissions.
3) Edit/Work together on a shared document.
4) Allow all the different editing options similar to Microsoft word.
5) Google Docs Offline Feature support?


**Estimation:**
1) Storage: 
Per user data on average = 10MB
Number of users 1 Billion = 10^9 * 10 & 10^6 = 10 Peta Bytes.

2) Traffic Pattern:
a) Number of fetches of documents per day - Lets say 1 Billion fetches happen per day.
QPS for fetches = 10^9/3600/24 = 11000 QPS. Is this high/low how does this impact design? Should be aware of time taken to retrieve data from SSD vs memory etc.

b) Number of simultaneous users editing/collaborating on a document.
Lets say we need to support up to 10 simultaneous editors.
Lets say upto 100 people can view the document at the same time.

**Design Goals:**
1) Latency - Critical. Since people are collaborating on a documents live, we would want the writes to be immediately seen by all the people involved.
2) Consistency - Critical, we would want all the viewers to see the same information when collaborating live.
For shared documents, that are meant to be viewed after edits it may be ok to have some delays or inconsistencies.
Also for storage permissions, we want all the machines to have the same permissions for a folder/file.

3) Availability - Important, But consistency should be chosen over availability to enable collaboration.

**High Level Design:**
1) APIs 
Result UpdateDocument(user_id)
Result SaveDocument(user_id,docName)
Result ShareDocument(user_id,toUsers)

2) Message Flow:

**DeepDive:**
1) Fault Tolerance:
2) Storage:
a) Sharding?
b) SQL vs NOSQL? 
c) Schema?

3) Live edits and simultaneous views?
a) How do live edits work? How all the users are able to see the updates live?
Lets say 2 users are editing at same time, then revision history needs to be tracked and operational transformation might have to happen to let people work together on the same document.

https://en.wikipedia.org/wiki/Operational_transformation

4) Access control:
a) This can be complicated at scale. For example lets say a user needs to be removed from a list of people who can 
access a folder, then this needs to propagated to all the children in the folder. Latency here might be critical.
b) Consistency: When there are multiple replicas of a document and the permissions are updated, it might be difficult and time consuming to  keep the consistency for all the documents permissions at same time.

5) Google Offline feature?
Cache documents on a local machine and push when connected to internet? Not exactly sure.


 


