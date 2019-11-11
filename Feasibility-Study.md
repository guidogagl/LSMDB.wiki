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
 
Taking in considerations **Key-Value databases**, we could store this for this entities and retrieve them in a simpler and faster way, since that key-value databases offer this opportunity; furthermore some problems that happen with this kind of database, for example the typeless of the values, are not very important because, in the application, is quite simply identify them for the user.

Another observation around key-value databases would be that it is not too expensive, neither in term of money, neither in terms of complexity, to create a little cluster of key-value databases with replications to avoid system failures in case that the network failed.
 
Considering that key-value databases use a NoSQL relational model, they not provides ACID transaction, so it could be quite difficult use them for the entire application, since that the application needs to handle financial datas. Despite that, it could be interesting deepen the knowledge of the feasibility to integrate key-value databases in the application since they could solve the problems explained in the first part of this section. 

# Justification
In this section there are analysed justifications about translating the data model of application's database from a relational MySQL to a key-value ones.

A key-value database, or key-value store, is a data storage paradigm designed for storing, retrieving, and managing associative arrays, a data structure more commonly known today as a dictionary or hash table. Dictionaries contain a collection of objects, or records, which in turn have many different fields within them, each containing data. These records are stored and retrieved using a key that uniquely identifies the record, and is used to quickly find the data within the database.

Another example of key-value database is Oracle NoSQL Database. Oracle NoSQL Database provides a key-value paradigm to the application developer. Every entity (record) is a set of key-value pairs. A key has multiple components, specified as an ordered list. The major key identifies the entity and consists of the leading components of the key. The subsequent components are called minor keys. This organization is similar to a directory path specification in a file system (e.g., /Major/minor1/minor2/). The “value” part of the key-value pair is simply an uninterpreted string of bytes of arbitrary length

| key 	| value        	|
|-----	|--------------	|
| id1 	| value_of_id1 	|
| id2 	| value_of_id2 	|
| id3 	| value_of_id3 	| 



# Solution
In this section there are analysed the main problems and the proposed solutions regarding the possibility to translate the data model, for this application, from MySQL to a key-value model.

Start to consider the ER diagram of the database, used in the application, shown in the picture below:
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/ER.png)

The entities of this database are strongly related one to each other. Every relationship's type are "one to many" and there are entity which, alone, are not very meaningful. This kind of model is not simply to translate to a not-relational one.


