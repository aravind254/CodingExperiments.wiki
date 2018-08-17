Link: https://www.youtube.com/watch?v=zKPNUMkwOJE

**Features**
1) One to One chat
a) send text 
b) send image
2) Group Chat
3) Online/Offline notification of friends.
4) Read/Delivered notifications

**Estimation**


**Design Goals:**


**Unique thinks about Messenger:**
1) Needs WebSockets to facilitate bidirectional connection between server and client. Once Websockets are open with a server, all communication from client goes to that server.
2) HeartBeat needs to happen between Client and Server. Useful for Online/Offline.
3) BlobStorage can be used for images/videos etc. Link to this URL can be stored in the Database.

**Database schema:**
1) User Table 
2) Conversation table
3) Read Table
4) Unread table





