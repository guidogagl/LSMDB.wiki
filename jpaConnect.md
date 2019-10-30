
# jpaConnect

Package _jpaConnect_ is made up of three classes (_DepositoDati_, _FundracingManager_, _FundracingEntityManager_) which act as intermediaries between package _application_ and package _jpaEntities_.

**1)DepositoDati***
Class _DepositoDati_ operates closest to the front-end layer and shields from class Fundracing the other two classes, as _Fundracing_ will only use instances of _FundracingManager_ (and through a deference mechanism, of _FundracingEntityManager_) through _DepositoDati_. On the other hand, _DepositoDati_ relies on a reference to _FundracingManager_, a private attribute of its, to interact with FundracingEntityManager, which has the responsability to handle the entities as placeholders for the actual tables in the database.

The main mechanism of a procedure in _DepositoDati_ is the following:

```
create FundracingManager object;
if creation succesful:
      //execute query or CRUD operation through the FundracingManager reference
      close connection
```
Through _DepositoDati_ it is possible to:
- retrieve information from the Progetto Table in the database and expose it to _Fundracing_, which will then expose them in the Project Table.
- insert a new project:
- delete an existing project: 
- update the stake of a project
- insert a new agency.
- check if an agency is already in the network.
- send a new message to an agency in the network:
- delete a message;
- handle the stakes given to the various projects by the agency;
- handle each project's information which will be shown in the Project Table.


