
# jpaConnect

Package _jpaConnect_ is made up of three classes (_DepositoDati_, _FundracingManager_, _FundracingEntityManager_) which act as intermediaries between package _application_ and package _jpaEntities_.

**1)DepositoDati**

Class _DepositoDati_ operates closest to the front-end layer and shields from class Fundracing the other two classes, as _Fundracing_ and _RegistrationForm_ will only use instances of _FundracingManager_ (and through a deference mechanism, of _FundracingEntityManager_) through _DepositoDati_. On the other hand, _DepositoDati_ relies on a reference to _FundracingManager_, a private attribute of its, to interact with FundracingEntityManager, which has the responsability to handle the entities as placeholders for the actual tables in the database.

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

**2)FundracingManager**

Class FundracingManager has the responsability to handle the CRUD operations and the query mechanism. Thus:
- it presents CRUD and query _parametrized_ <T> methods, astracting the mechanism to the different applications of the methods. In our application, T might be either a Long or a class belonging to package _jpaEntities_.
In the case of CRUD operations
```
create FundracingEntityManager object;
if creation succesful:
      //execute query or CRUD operation through the FundracingEntityManager reference
      close connection
else:
      notify that the creation was not possible
```
Two kinds of query are presented:
 
- when a list of objects of type <T> is to be retrieved, it is invocked public method
```
public <T> List<T> query(Class<T> tableClass, String sql )
```
where _tableClass_ is the entity on which the _sql_ query will be executed.
The general scheme is 
```
create new FundracingEntityManager and assign it to the reference
if creation not successful (isSetup returns false):
      notify that the creation was not possible
operate query through the reference and save result on List<T> instance
close the connection on the reference
return List<T> instance
```
- when only an istance of <T> is to be retrieved, it is invocked public method
```
public <T> T singleReturnQuery(Class<T> tableClass, String sql ){
```
which operates exactly as the above method, except for the fact that the result of the _singleReturnQuery_ operated on the FundracingEntityManager instance is saved on a T object that is then returned.


A method is also provided to check wheter the query was successful:
```
public int executeUpdateQuery( String sql )
```
Class FundracingManager also provides both parametrized and type specific CRUD methods. This duality is needed because _DepositoDati_-side only entity-specific methods are invoked on FundracingManager references (e.g. updateAgency) and the responsability to call the corresponding parametrized method relies on _FundracingManager_.

**3)FundracingEntityManager**

Class FundracingEntityManager, as the name suggests, has the responsability to actually manage and perform the CRUD operations and query on the entities. It has no contact with the front-end side of the application, as it is shielded from _DepositoDati_ by _FundracingManager_, and thus presents solely parametrized methods.
The CRUD operations are performed following this scheme:
```
check if EntityManager initialisation was successful (through isSetup() method)
if successful:
      initiate transaction on EntityManager reference
      execute CRUD operation
      close transaction
      if EntityNotFoundException exception catched, return null
if exception of type Exception catched, return null
```
The queries, once again differentiated in two methods, depending on wheter a List<T> or a single object of type T is returned, are handled according to this scheme:

```
check if EntityManager initialisation was successful (through isSetup() method)
if successful:
      create query on Entity Manager reference and save the result
      if NoResultException exception thrown, return null
      return the result
```

