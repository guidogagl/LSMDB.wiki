### Summary
In this study is analyses the possibility of translating the data model used in the project "My Fundracing Project" - MySQL relational model -  or even just a portion of it, to a key-value model.

The study is divided in 3 parts: in the first it is analyses the structure of the key-value data model and it is explains the reason why it would be interesting to apply this feature to the project; in the second one the main problems regarding the change of the data model are explained and in the last one there are purposed a solution and a benefit-cost analysis.

The sections of this paper are divided as shown below

* Introduction
* Justification
* Solution
* Benefit-Cost Analysis

# Introduction

At this state the application could have some little failure that probably could corrupt the functionalities of all the application network. For example, if the MySQL Server crash or simply go offline, this represent a single point of failure for the software: none of clients could not connect to the server and therefore they could not running correctly the application.

This important issue could be simply solved by using a little cluster of MySQL Server, obtaining a network of servers all with the same informations. This solution could be implemented, despite it is very expensive in terms of money, but it would add a lot of complexity to the application. For example: every node of the cluster would have to be updated every time there is even a single transaction. 

Another observation that could be done at this state would be that not all the database strongly require to use a relational data model. Indeed, despite the main feature of the database is to handle financial data, that is important are deal with an ACID way, all of the other datas that are handled by the database has no strong requirements in terms of ACID features.

For example if an agency sends message to another one, the most important thing is that the message arrives to the second one, possibly in the shortest time possibile. In order to do this it would be enough to create a peer2peer connection between the two agencies; so is not too important that the transaction is done in an ACID way: ones the message is received, it is not important that it remains durable in the database.  

Furthermore all the informations used by the users in the front-end of the application have not a complex structure and they are also not strongly related. In particular they are:

* Project's list with some additional attributes
* Messages' list
* Agencies name's list 

The simplicity of this "user-entities", in terms of "not-relationship" (they not have to be joined) is due to the fact that they are not really stored in the database but they are every time calculated by it, using his data, and than they are sanded by it to users.  
 
Taking in considerations **Key-Value databases** for this entity, we could store this information and retrieve them in a simpler and faster way, since that key-value databases offer this opportunity.
  

 




 


