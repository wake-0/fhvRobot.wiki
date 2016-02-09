
# Implementation

The system consists of four parts: Server, Roboters, Apps and GameServer. Graphic TODO shows these parts. The communication between Server <--> Robot and server <--> App is a persistend connection which uses heartbeats to ensure the connection. Between GameServer and Server the requests are only send from the GameServer, this means it is no persistend connection. The server is public so that everyone from everywhere can connect to it by using the App. The App should be on the Android-Store as free download. 

![](img/SystemArchitecture.jpg)\ 
