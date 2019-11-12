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

In the first sub-section there are explained the main features of the key-value databases; in the second one, there are the main advantages to switch to a distributed key-value data model; finally in the last one there are the conclusions about the improvements that switch to a key-value model would represent for the application.

## Key-Value Features
A key-value database, or key-value store, is a data storage paradigm designed for storing, retrieving, and managing associative arrays, a data structure more commonly known today as a dictionary or hash table.

This hash tables contain a collection of objects, or records, which in turn have many different fields within them, each containing data. These records are stored and retrieved using a key that uniquely identifies the record, and is used to quickly find the data within the database.

A simple example of the representation of a key-value data structure is shown in the table below, where "key" column refer to the index of the array end "value" ones refer to the values stored at the corresponding index.

| key 	| value        	|
|-----	|--------------	|
| id1 	| value_of_id1 	|
| id2 	| value_of_id2 	|
| id3 	| value_of_id3 	| 

The main essential features of key-value database regard to their
* simplicity
* speed
* scalability

## Distributed data store
Distributed databases are usually non-relational databases that enable a quick access to data over a large number of nodes. Some distributed databases expose rich query abilities while others are limited to a key-value store semantics.

### Shard
A database shard is horizontal partition of data in a database.

There are numerous advantages to the horizontal partitioning approach. Since the tables are divided and distributed into multiple servers, the total number of rows in each table in each database is reduced. 

This reduces index size, which generally improves search performance. A database shard can be placed on separate hardware, and multiple shards can be placed on multiple machines. This enables a distribution of the database over a large number of machines, greatly improving performance. In addition, if the database shard is based on some real-world segmentation of the data (e.g., European customers v. American customers) then it may be possible to infer the appropriate shard membership easily and automatically, and query only the relevant shard.

Disadvantages include:
* A heavier reliance on the interconnection between servers
* Increased latency when querying, especially where more than one shard must be searched.
* Data or indexes are often only sharded one way, so that some searches are optimal, and others are slow or impossible.
* Issues of consistency and durability due to the more complex failure modes of a set of servers, which often result in systems making no guarantees about cross-shard consistency or durability

Considering a **key-value** database a lot of disadvantages could be avoided simply implementing the partition of the nodes in a good way. 

If it is created a horizontal partition considering only the requests that different clients made on the cluster, the first three points of disadvantages could be solved. This because **key-value** model doesn't provide relational constraints, in this case splitting database in parts not so logically correlated, doesn't require that servers in the cluster must made  operations to ensure consistency of the datas. 

## Conclusions
The implementation of a key-value data model in the application, could improve the performance of the system due to the advantages listed in the points above.

Specifically, at the clients side, due to high speed performance in write/read of the application, the translating of the data model could improve clients responsiveness.     

At the server side, creating a key-value cluster could avoid the single point of failure represented by the presence of a single MySQL server, like network fails. 

 
# Solution
In this section there are analysed the main problems and the proposed solutions regarding the possibility to translate the data model, for this application, from MySQL to a key-value model.

Start to consider the ER diagram of the database, used in the application, shown in the picture below:
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/ER.png)

The entities of this database are strongly related one to each other. Every relationship's type are "one to many" and there are entity which, alone, are not very meaningful. This kind of model is not simply to translate to a not-relational one.

In order to simplify the data model it is supposed that every client could connect itself to his personal key-value database, which maintains only his specific informations. In this case the MySQL server remains online maintaining the relational model, which is important for the application since the necessity to elaborate datas which represent financial and communication informations. 

The software architecture of this model is explained in the figure below.
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/fs_sfw_arch.png)

Since that every client has it's own key-value database, the data model could be simplify in order to retrieve only the client-related informations and not the entire data model. In order to do this every entities of the relational data-model has to be analysed, trying to understand if it is necessary or not in the new model.

 

