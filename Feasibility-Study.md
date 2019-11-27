### Summary
In this study is analysed the possibility of translating the data model used in the project "My Fundracing Project" - MySQL relational model -  or even just a portion of it, to a key-value model.

The study is divided in 3 parts: in the first one it is analysed the structure of the key-value data model and explained the reason why it would be interesting to apply this feature to the project; in the second one the main problems regarding the change of the data model are explained and there are some solutions proposed; finally in the last one a benefit-cost analysis is realized to conclude the feasibility study.

The sections of this paper are divided as shown below

* Introduction
* Justification
* Solution
* Benefit-Cost Analysis

# Introduction

At this state, the application could have some little failure that may corrupt the functionalities of all the application network. For example, if the MySQL Server crashes or simply goes offline, this represents a single point of failure for the software: none of the clients would then be able to connect to the server and correctly run the application.


This important issue could be simply solved by using a little cluster of MySQL Server, obtaining a network of servers all with the same informations. This solution could be implemented, despite being very expensive in terms of money, but it would add a lot in terms of complexity to the application. For example: every node of the cluster would have to be updated every time there is even a single transaction.


Another observation that could be done at this state is that not all the informations stored in the database strongly require to use a relational data model. Indeed, despite the main feature of the database is to handle financial data, and that type of data requires to be dealt in an ACID way, all of the other data that are handled by the database have no strong requirements in terms of ACID features.
For example, if an agency sends a message to another one, the most important thing is that the message arrives to the second one, possibly in the shortest time possibile. In order to do so it would be possible to create a peer2peer connection between the two agencies; so it is not mandatory that the transaction is done in an ACID way, in fact when the message is received, is not important that it remains durable in the database.

Furthermore all the informations used by the users in the front-end of the application have not a complex structure and are also not strongly related between themselves. In particular they are:

* Project's list with some additional attributes
* Messages' list
* Agencies name's list 

The simplicity of these "user-entities", in terms of "not-relationship" (they don’t have to be joined) is given by the fact that some informations are not actually stored in the database but rather are every time calculated by it, using its data, and then sent to the users.  
 
Taking in consideration **Key-Value databases**, we could store these particular informations for the entities and retrieve them, when it's needed, in a simpler and faster way because the key-value databases offers this opportunity; furthermore some problems that happen with this kind of database, for example the typelessness of the values, are not very important because in the application is quite simply to identify them for the user.

Another observation about key-value databases is that it is not too expensive, neither in terms of money nor in terms of complexity, to create a little cluster of key-value databases with replications to avoid system failures in case that the network failed.
 
Considering that key-value databases use a NoSQL relational model, they don't always provide ACID transaction, so it could be quite difficult to use them for the entire application, since the application has to handle financial datas. Despite that, it could be interesting to deepen the knowledge of the feasibility of integrating key-value databases in the application since they could solve the problems explained in the first part of this section.


# Justification
In this section there are analysed justifications about translating the data model of application's database from a relational MySQL to a key-value one.

In the first sub-section there are explained the main features of the key-value databases; in the second one there are the main advantages of switching to a distributed key-value data model; finally, in the last one, there are the conclusions about the improvements that switching to a key-value model would represent for the application.

## Key-Value Features
A key-value database, or a key-value store, is a data storage paradigm designed for storing, retrieving, and managing associative arrays, a data structure more commonly known today as a dictionary or hash table.

These hash tables contain a collection of objects, or records, which in turn have many different fields within them, each one containing data. These records are stored and retrieved using a key that uniquely identifies the record and is used to quickly find the data within the database.

A simple example of the representation of a key-value data structure is shown in the table below where "key" column refers to the index of the array and "value" ones refer to the value stored at the corresponding index.

| key 	| value        	|
|-----	|--------------	|
| id1 	| value_of_id1 	|
| id2 	| value_of_id2 	|
| id3 	| value_of_id3 	| 

The main essential features of key-value databases are related to their
* simplicity
* speed
* scalability

## Distributed data store
Distributed databases are usually non-relational databases that enable a quick access to data over a large number of nodes. Some distributed databases expose rich query abilities whereas others are limited to a key-value store semantics.

### Shard
A database shard is a horizontal partition of data in a database.

There are many advantages to the horizontal partitioning approach. Since the tables are divided and distributed into multiple servers, the total number of rows in each table in each database is reduced. 

This reduces index size, which generally improves search performance. A database shard can be placed on separate hardware and multiple shards can be placed on multiple machines. This enables a distribution of the database over a large number of machines, thus greatly improving the overall performance. In addition, if the database shard is based on some real-world segmentation of the data (e.g., European customers v. American customers) then it may be possible to deduct the appropriate shard membership easily and automatically, and query only the relevant shard.

Disadvantages include:
* A heavier reliance on the interconnection between servers
* Increased latency when querying, especially where more than one shard must be searched.
* Data or indexes are often only sharded one way, so that some searches are optimal, and others are slow or impossible.
* Issues of consistency and durability due to the more complex failure modes of a set of servers, which often result in systems making no guarantees about cross-shard consistency or durability

Considering a **key-value** database a lot of disadvantages could be avoided simply by implementing the partition of the nodes in a good way. 

If it is created a horizontal partition considering only the requests that different clients make on the cluster, the first three points of disadvantages could be solved. This because **key-value** model doesn't provide relational constraints, so in our case splitting database in parts not so logically correlated  doesn't require to the servers in the cluster to make operations to ensure consistency of the datas. 

## Conclusions
The implementation of a key-value data model in the application could improve the performance of the system due to the advantages listed in the points above.

Specifically, at the clients side, due to high speed performance in write/read of the application, the translating of the data model could improve client responsiveness.     

At the server side, creating a key-value cluster could avoid the single point of failure represented by the presence of a single MySQL server, such as network fails. 

 
# Solution
In this section there are analyzed the main problems and the proposed solutions regarding the possibility to translate the data mode for this application from MySQL to a key-value model.

We start from doing some considerations on the ER diagram of the database  used in the application and shown in the picture below:
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/ER.png)

The entities of this database are strongly related between themselves. Every relationship types are "one to many" and there are entity which alone are not very meaningful. This kind of model is not simple to translate to a not-relational one.

The reason of the complexity of doing such a thing is that it is necessary to translate the relationship between all the entities of the relational model in the key-value ones. Due to do this the key-value data model has to provide a very complex structure of the key ( in particular when there are more than one "foreign-key" in the relational model, a case that happens in the database shown before, for example with the entity _Finanziamento_  ).

Even if it would be possibile to translate the entire model of the data structure this would create a lot of complexity in the key-structure and it would compromise the clarity and the readability of the model. Due to the fact that the system would like to acquire both high performance and data organisation in order to handle financial and sensitive data ( as passwords ), the best solution would be to simplify the data model first and then translate it.  

In order to simplify the data model it is supposed that every client could connect itself to its personal key-value database, which maintains only its client-specific informations. In this case the MySQL server remains online maintaining the relational model, important for the application given the necessity to elaborate datas that represent financial and communication informations. 

The software architecture of this model is explained in the figure below.

![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/fs_sfw_arch.png)

Since that every client has its own key-value database, the data model could be simplified in order to retrieve only the client-related informations and not the entire data model. In order to do so every entities of the relational data-model has to be analysed trying to understand if it is necessary or not in the new model.

Before doing that it is important to make another observation: if every client comunicates with its key-value database and every key-value database comunicates with the main server, the result is that in the network there are spread informations between every databases, that have to be handled. So switching from a single database structure to a distributed ones introduces the necessity to solve the CAP Theorem.

## CAP Theorem - Analysis
In order to solve the Bewer's Theorem the system must provide two of this tree feature, in order consistency, availability and partition protection, but it can not provide all of that.

Due to the specific application features, the following one are chosen: ​
* Availability​ - Companies enjoy the application to finance or create projects. If they can't, the application is useless. So the system must guarantee that data are always available.​

* Partition Protection ​- Since key-value database is implemented like a personal client store, there is no reason why a partition of the network must interfere with other clients' work. In addition, due to the fact that companies want to earn and spend money in the application, it could not be tolerated that a partition of the network could invalidate a finance transaction that must be always permitted and ensured.  ​

So, due to the CAP Theorem, the system is built not to provide a strong consistency of the data, which can be implemented in a softer way. ​

## CAP Theorem - Solution
In order to guarantee both availability and partition protection, the system must be implemented in a proper way. 

First of all to guarantee availability it is important that every client is able to query both key-value database and MySQL server. If the key-value database do not respond, the client could retrieve informations querying the MySQL server.

In addition, due to the fact that the system must guarantee both partition protection and availability, it is important to make a **two-phase commit** procedure between the two databases. 
In fact this implementation avoids the lost of informations if a part of the network fails: all transactions must be performed to the key-value database and than they copied to the MySQL server. In case that MySQL goes offline, the key-value database maintains transactions in memory and must wait that MySQL returns online. In case that key-value database goes offline, instead client must perform all transaction directly to MySQL server.

Since that there is the necessity to maintains a certain level of **consistency** of the datas on the nodes, it is necessary to provide an update-routine that periodically gets all the updated information from the MySQL server and replace the old-ones in the key-value database.

## Key-Value database analysis
Due to the fact that the system has to perform a two-phase commit it is important to understand what informations the clients have to **write** and **reads**. If the key-value database store only this two type of informations (reads-information and writes-informations) the structure of the data-model could be more simply than the relational one.

### Reads-informations
It starts from the consideration that the key-value model has to handle only the specific-client-side information that are stored in the relational model. If this kinds of information are extracted from the relational model a new relational model, as shown below, is obtained.

![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/er_simply.png)

Every client needs to read specific informations obtained by querying the MySQL server. Specifically every client needs to read:

* Azienda table - because the attribute of this entity are shown by the application to the user and permits to do the login. ​

* Messaggio table - because the application must show messages sended to the client. It is not important to store all the informations of the Messaggio table but only the rows containing informations about the messages sended to the client. Due to this the relationship _Mittenza_ is deprecated in the simplify relational model and it is not translated in the key-value ones.

* Progetto table - because the attributes of this entity are shown by the application to the user. Furthermore the MySQL Server calculates even the "progress" and the "stake" values for each project when the client asks for the projects. This two informations, that are strongly client related ( in particular the stakes one ), can be stored together with the Progetto table ones. Due to this the _Finanziamento_ relationship could be simplified. Moreover client needs to know even what agency is the owner of a Progetto entity; this information is represented by the _Possesso_  relationship in the relational model and could be translated in the key-value one as a value ( the primary key of Azienda Table ) of the entity Progetto. 

An example of the bucket is shown below:

### Writes-informations
Every client needs to write only few informations to the server; these informations are stored by MySQL-server and, in order to make a two-phase commit, are previously stored in the key-value database, so it is important to keep all the informations consistent with the relational model.

The picture below shows the simplified ER relational model in order to retrieve only the write-client-side information. 
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/er_simply_wr.png)

* Progetto table - the application permits to every client to insert a new project into the MySQL-database; in this case, the Progetto information are only the ones requested in the relational model.

* Finanziamento table -  when clients fund one project in the application, one row of this table must be inserted in the MySQL database.  

* Messaggio table - when clients send messages to each other, this information is shared by them storing it in the MySQL database.



In addition every client could also update or delete the first two of this informations; this action in a key-value database is the same as a "write" operation, but it has to be translate to a relational insert-update-delete ones. 

In order to do this the key-value database must store additional information: for the **delete** ones, it is necessary to store the "action" that MySQL must perform ( delete ), the name of the entity involved ( Finanziamento or Progetto ) and its identifier. For the **update** ones instead, it is necessary not only the "action" (update), the name and the identifier of the entity, but also the name of the attribute that they want to change and its updated value.

Let us note that for logical and consistency reasons, agencies are to be inserted - and thus _written_ - directly in the MySQL database.
An example of bucket might be the following:

### Choose the key
In a key-value database, the **key** is represented by a string that identifies uniquely a value in the model. In this case, the **values** of the key-value database are related to the values of the **attributes** of entities in the relational model.

In order to identify a value of the relational model it is necessary to represent the key in a proper way since that the system has to provide communications between the two model ( key-value and relational ) and between the client and the key-value model.

First of all, since informations are very logically divided from each other, it is necessary to identify the type of this information, in a way that the system can understand if this information has to be communicated to the client or to the MySQL server. So the **key** of the key-value database must firstly identify this type: **read** or **write**.

Then, if the information is related to a **write** operation it is important to identify which operation it is related in the relational model **insert, update or delete**.

Finally the key must show the **entity** related to the information stored, the **primary-key** that identifies the row of the relational model related to the information and, at the end, the name of the attribute of the relational model related to the information stored.

An example of bucket is shown below:

```
read:AziendaEntity:Tesla:password=Tesla
read:AziendaEntity:Tesla:urlLogo=https://it.wikipedia.org/wiki/Tesla_(azienda)#/media/File:Tesla_Motors.svg
read:AziendaEntity:Tesla:urlSito=www.tesla.com
read:AziendaEntity:Tesla:indirizzo= Via Ripafratta 13, Abbasanta
read:AziendaEntity:Tesla:cap= 09071

read:MessaggioEntity:213:testo= Per favore finanziami!
read:MessaggioEntity:213:stake=2000
read:MessaggioEntity:213:data= 2019/12/23
read:MessaggioEntity:213:destinatario=Ecord
read:MessaggioEntity:213:mittente=Tesla
read:MessaggioEntity:213:progetto= Abbattiamo le barriere

read:ProgettoEntity:2143:nome= Ampliamento ala ovest
read:ProgettoEntity:2143:descrizione= Ampliamento ala ovest ambulatorio 14 Abbasanta Centro
read:ProgettoEntity:2143:budget= 900000
read:ProgettoEntity:2143:progress=23.3
read:ProgettoEntity:2143:stake=2300
read:ProgettoEntity:2143:azienda=Ecord

write:insert:MessaggioEntity:434341:testo = Finanzia il mio progetto
write:insert:MessaggioEntity:434341:stake = 20000
write:insert:MessaggioEntity:434341:data = 2019/12/17
write:insert:MessaggioEntity:434341:destinatario=Ecord
write:insert:MessaggioEntity:434341:mittente=Tesla
write:insert:MessaggioEntity:434341:progetto= Abbattiamo le barriere

write:insert:ProgettoEntity:4343:nome= Chiusura conto
write:insert:ProgettoEntity:4343:descrizione= Vogliamo chiudere il conto dell'azienda
write:insert:ProgettoEntity:4343:budget= 900000
write:insert:ProgettoEntity:4343:progress=23.3
write:insert:ProgettoEntity:4343:stake=2300
write:insert:ProgettoEntity:4343:azienda=Ecord

write:insert:FinanziamentoEntity:3232:budget = 4500
write:insert:FinanziamentoEntity:3232:azienda = GB
write:insert:FinanziamentoEntity:3232:progetto = NewProject


write:delete:ProgettoEntity:132323

write:delete:MessaggioEntity:1212

write:delete:FinanziamentoEntity:65


write:update:FinanziamentoEntity:2345:budget = 5900
write:update:FinanziamentoEntity:2345:azienda = Ecord
write:update:FinanziamentoEntity:2345:progetto = MyProject

write:update:ProgettoEntity:131:nome = MyProject
write:update:ProgettoEntity:131:descrizione = Voglio portare l'uomo sulla Luna
write:update:ProgettoEntity:131:budget = 34000
write:update:ProgettoEntity:131:azienda = Ecord
write:insert:ProgettoEntity:131:progress=23.3
write:insert:ProgettoEntity:131:stake=2300

write:update:MessaggioEntity:545:testo=Finanzia il mio progetto
write:update:MessaggioEntity:545:progetto= Progetto939
write:update:MessaggioEntity:545:destinatario=Ecord
write:update:MessaggioEntity:545:mittente=Tesla
write:update:MessaggioEntity:545:stake = 4000
write:update:MessaggioEntity:545:data = 2019/12/24
```

### Sharding
At this point it is possibile to make another observation: there is no reason to store all of these information together in the same database. In fact the read-information and the write-information are not strong logically correlated and they are requested and inserted from the key-value database in different part of the entire system at different times.

So it is possibile to split in two parts the key-value database in the horizontal way putting all of the read-information in one node and all of the write-ones in other ones.

This implementation strongly increments the horizontal scalability of the key-value data model and strongly increases the partition-protection and availability of the entire system: if one of this two nodes goes offline, the system could start to comunicate with the MySQL-server only for the specific type of data stored in the offline-node and continue to use the online-one as usual. 

The picture below shows the software architecture of the sharded-model
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/sf_arch_sh1.png)

Another advantage of this solution is related to the choice of the key in the key-value database: since that the write-informations and the read-informations are store in two different nodes, there is no reason to discern this two information using the key, that is related to the information stored in one particular node.

So in this case it is possibile to simply eliminate the "read" and "write" keyword inserted in the key before, simplifying the key structure.

In the "write" shard one may have:
```
insert:MessaggioEntity:434341:testo = Finanzia il mio progetto
insert:MessaggioEntity:434341:stake = 20000
insert:MessaggioEntity:434341:data = 2019/12/17
insert:MessaggioEntity:43431:destinatario=Tesla
insert:MessaggioEntity:43431:mittente=Ecord
insert:MessaggioEntity:43431:progetto=MyProject

insert:ProgettoEntity:4343:nome= Chiusura conto
insert:ProgettoEntity:4343:descrizione= Vogliamo chiudere il conto dell'azienda
insert:ProgettoEntity:4343:budget= 900000
insert:ProgettoEntity:4343:progress=23.3
insert:ProgettoEntity:4343:stake=2300
insert:ProgettoEntity:4343:azienda=Ecord

insert:FinanziamentoEntity:3232:budget = 4500
insert:FinanziamentoEntity:3232:azienda = GB
insert:FinanziamentoEntity:3232:progetto = NewProject


delete:ProgettoEntity:132323

delete:MessaggioEntity:44

delete:FinanziamentoEntity:342

update:FinanziamentoEntity:2345:budget=5900
update:FinanziamentoEntity:2345:azienda=Ecord
update:FinanziamentoEntity:2345:progetto = MyProject

update:ProgettoEntity:131:nome = MyProject
update:ProgettoEntity:131:descrizione = Voglio portare l'uomo sulla Luna
update:ProgettoEntity:131:budget = 34000
update:ProgettoEntity:131:azienda = Ecord
update:ProgettoEntity:131:progress=54.3
update:ProgettoEntity:4343:stake=3400


update:MessaggioEntity:545:testo=Finanzia il mio progetto
update:MessaggioEntity:545:progetto= Progetto939
update:MessaggioEntity:545:destinatario=Ecord
update:MessaggioEntity:545:mittente=Tesla
update:MessaggioEntity:545:stake = 4000
update:MessaggioEntity:545:data = 2019/12/24
```
In the "read" shard one may have:
```
ProgettoEntity:3232:nome=Parigi2019
ProgettoEntity:3232:descrizione=Andiamo a Parigi
ProgettoEntity:3232:budget=32400
ProgettoEntity:3232:azienda=Tesla
ProgettoEntity:3232:progress=23.3
ProgettoEntity:3232:stake=2300

MessaggioEntity:12:testo= Necessario finanziamento!
MessaggioEntity:12:stake=2500
MessaggioEntity:12:data= 2019/11/14
MessaggioEntity:12:destinatario=Tesla
MessaggioEntity12:mittente=Ecord
MessaggioEntity:12:progetto= MyProject


AziendaEntity:Tesla:password=Tesla
AziendaEntity:Tesla:urlLogo=https://it.wikipedia.org/wiki/Tesla_(azienda)#/media/File:Tesla_Motors.svg
AziendaEntity:Tesla:urlSito=www.tesla.com
AziendaEntity:Tesla:indirizzo= Via Ripafratta 13, Abbasanta
AziendaEntity:Tesla:cap= 09071
``` 

Following this though flow it is possible to apply all the considerations done from the read and write informations, with the update, insert and delete ones. In order to do this, it is necessary to create a cluster of 4 shards, such that  every one of them contains its specific information. This method simplifes a lot the key structure of the key-value model, that in this case will became the same for all the shards.

The picture below shows the software architecture of the new system with a cluster of 4 shard.
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/fs_sfw_sh2.png)

In the "read" shard one may have:

```
ProgettoEntity:3232:nome=Parigi2019
ProgettoEntity:3232:descrizione=Andiamo a Parigi
ProgettoEntity:3232:budget=32400
ProgettoEntity:3232:azienda=Tesla
ProgettoEntity:3232:progress=23.3
ProgettoEntity:3232:stake=2300

MessaggioEntity:12:testo= Necessario finanziamento!
MessaggioEntity:12:stake=2500
MessaggioEntity:12:data= 2019/11/14
MessaggioEntity:12:destinatario=Tesla
MessaggioEntity12:mittente=Ecord
MessaggioEntity:12:progetto= MyProject

AziendaEntity:Tesla:password=Tesla
AziendaEntity:Tesla:urlLogo=https://it.wikipedia.org/wiki/Tesla_(azienda)#/media/File:Tesla_Motors.svg
AziendaEntity:Tesla:urlSito=www.tesla.com
AziendaEntity:Tesla:indirizzo= Via Ripafratta 13, Abbasanta
AziendaEntity:Tesla:cap= 09071

```

In the "update" shard one may have:
```
FinanziamentoEntity:15:budget=2300
FinanziamentoEntity:15:progetto=MyProject
FinanziamentoEntity:15:azienda=Ecord

ProgettoEntity:43:nome=Parigi2019
ProgettoEntity:43:descrizione=Andiamo a Parigi
ProgettoEntity:43:budget=32400
ProgettoEntity:43:azienda=Tesla
ProgettoEntity:43:progress=2.89
ProgettoEntity:43:stake=1000

MessaggioEntity:65:testo= Necessario finanziamento!
MessaggioEntity:65:stake=2500
MessaggioEntity:65:data= 2019/11/14
MessaggioEntity:65:destinatario=Tesla
MessaggioEntity:65:mittente=Ecord
MessaggioEntity:65:progetto= MyProject
```

In the "delete" shard one may have:
```
MessaggioEntity:25

ProgettoEntity:43

FinanziamentoEntity:57
```
In the "insert shard one may have:
```
FinanziamentoEntity:43:budget=5600
FinanziamentoEntity:43:progetto=MyProject
FinanziamentoEntity:43:azienda=Tesla

ProgettoEntity:56:nome=WorldWideShut
ProgettoEntity:43:descrizione= Let us close the Internet
ProgettoEntity:43:budget=54400
ProgettoEntity:43:azienda=MyFirm
ProgettoEntity:43:progress=59
ProgettoEntity:43:stake=2300


MessaggioEntity:65:testo= Necessario finanziamento!
MessaggioEntity:65:stake=4300
MessaggioEntity:65:data= 2019/10/14
MessaggioEntity:65:destinatario=Tesla
MessaggioEntity:65:mittente=Ecord
MessaggioEntity:65:progetto= TheProject
```
# Benefits-Cost Analysis 
The translation between the initial MySQL data model and its software architecture to the new sharded key-value model changes drastically all back-end of the applications. 

This changes are related to the switch from a simple single-server multi-client architecture to a more complex ones with the presence of one MySQL main-server, a set of key-value sharded cluster for each clients and the clients applications.

The system explained above presents a lot of advantages from the previous ones; this advantages could be summarised as:

* **Drastic reduction of the request done to the MySQL server**: due to the fact that the majority of the operations done while running the application involves only the key-value part of the entire system.

* **Improvement of client responsiveness**: due to the fact that all the operations done by the client are performed a key-value database.

* **High protection to network fails**: due to the fact that the whole data model is distributed, the lost of a single node deteriorates the performance of the application but does nott invalidate complitely its usage.

Furthermore, this implementation provides a high level of scalability in terms of clients connected to the server because the insertion of a new client in the network doesn't represent an expensive increase of main-server work.  

The main **disadvantages** about the translation of the model regards the **cost** of this implementation: the system needs to provide a 4-node cluster to each client and the cost of this, given that this new architecture is done to manage an high increase in the number of the client joining the network, could be very high.

Despite this, a shard key-value database doesn't occupy a lot of memory and its handling is quite simple because it is only required to read and write a low number of informations from/to the server or from/to the client. So it is not necessary to use a server for each shard in the network: for example one solution could be to cluster the shards of the same type ( like read-shards ) and store them in the same server, or in a group of servers. This solution could decrease a lot the cost of the system but decrease at the same time the partition protection and availability of the systems. 

Another way to handle this could be to store all the shard-cluster on the client-side: in this case, the cost of this implementation in terms of money goes to zero and it doesn't represent a huge problem in terms of availability and partition protection: in fact, if one of the shard goes offline, this means that also the client is offline ( as they stay on the same node ) and thus it is not necessary to maintain the cluster available. Despite that this implementation put all the complexity to the client-side, that could be not strong enough to handle it.          

In this project, an implementation of this last solution explained is proposed, using LevelDb as a key-value database.
