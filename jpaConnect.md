## jpaConnect
JpaConnect is a package containing three classes (_DepositoDati_, _FundracingManager_, _FundracingEntityManager_) which act as intermediaries between package _application_ and package _jpaEntities_.
Class _DepositoDati_ operates closest to the front-end layer and shields from class Fundracing the other two classes, as _Fundracing_ will only use instances of _FundracingManager_ (and through a deference mechanism, of _FundracingEntityManager_) through _DepositoDati_. On the other hand, _DepositoDati_ relies on a reference to _FundracingManager_, a private attribute of its, to interact with FundracingEntityManager, which operates closest to jpaEntities and thus the bottom part of the backend layer.

![jpaConnect Class Scheme](https://github.com/guidogagl/LSMDB/blob/master/img/jpaConnect-1.png)
# DepositoDati
![deposito dati scheme](https://github.com/guidogagl/LSMDB/blob/master/img/DepositoDati.png)
Class DepositoDati inherits some characteristics from the Task0 implementation of the same class, which for further reference can be found in the _SQLConnect_ package. Unlike what happened before, now the reference of _DepositoDati_ used by _Fundracing_ will create first thing a reference to _FundracingManager_ that works as an handler:
```
fm = new FundracingManager();
        if( !fm.isSetup() ){
            System.out.print("Impossibile creare il manager del database \n");
            return null;
        }

```
Through this reference, it can:

-	retrieve information from the Entity Progetto Table in the database and expose it to _Fundracing_, which will then expose them in the Project Table. As discussed in the documentation of the application package, the information shown in the table changes with respect to wheter the user has logged in as an authenticated company or not.
- insert a new project, by fetching the agency responsible through it (represented in the database as a Azienda Entity) and exploiting the dedicated method of class _Fundracing Manager_:
```
        fm.createProject(val.get(0), Integer.parseInt(val.get(1)), val.get(2), ae );
```
- delete an existing project which the requesting agency owns: 
```
        fm.deleteProject(projectId);
```
- update the stake given to the project. An update will trigger also the update of the overall current funding to the project itself.

- insert a new agency. This happens after receiving a _submit_ trigger from class _RegistrationForm_ of package _application_.
- check if an agency is already in the network, by overriding a method which is also employed for the login mechanism, but with a different signature.

- insert a message to another agency in the network, submitting a funding request; the _date_ in which message was sent:
```
java.util.Date utilDate = new java.util.Date();
java.sql.Date date = new java.sql.Date(utilDate.getTime());
MessaggioEntity me = fm.createMessage( val.get(3), Integer.parseInt(val.get(4)), date, aeMitt, aeDest, pe );
```
- delete a message;

- handle the stakes given to the various projects by the agency;
- handle each project's information which will be shown in the visible interface beneath the Project Table.

# FundracingManager
![FundracingManager scheme](https://github.com/guidogagl/LSMDB/blob/master/img/DepositoDati(1)(1).jpg)


Class _FundracingManager_, responsability-wise, represents an intermediary between _DepositoDati_, which is more intertwined with the frontend application side, and _FundracingEntityManager_, which deals directly with the various entities of _jpaEntity_ package.
It has a set of private parametric methods which allow CRUD operations (insert, delete, update and read) by passying to its reference of class _FundracingEntityManager_ to concretely carry out those functionalities by handling entities belonging to the jpaEntities package. This is made possible by the means of an EntityManagerFactory which gets initialised inside the public constructor of the class, by invocking a dedicated private method:
```
factory = Persistence.createEntityManagerFactory("esercizio1");
```
Before each CRUD function, the reference to class FundracingEntityManager will be initialized by passing to its contructor the _factory_ attribute: 
```
fem = new FundracingEntityManager(factory);
if(fem == null){
     System.out.print("Impossibile costruire connessione con il database");
     return null;
        }
```
The parametrisation <T> allows the decuplication between the core operations, which remain the same regardless of the actual Entity employed (Azienda, Progetto, Messaggio or Finanziamento) and the use of FundracingManager's public crud methods, which have different name and signature depending on the DepositoDatis's method they are invocked in.
Let us analyse as an example the case of _agency deletion_.
The public method will receive as parameter the name of the agency to be deleted and shall invoke method delete, 
```
AziendaEntity ret = fem.delete(AziendaEntity.class, nomeAzienda);
```
whose parametrized corrispondent requires the specification of a class and of a String, both of parametrized type T.
```
private <T> T delete(Class<T> classTable, int id){
```
Class _FundracingManager_ also exposes a parametrized <T> query mechanism,.
It is presented one method that delegates to an instance of FundracingEntityManager the responsability to pratically execute the query in the String passed as argument on the table of the database indicated by the actual entity involved, represented here by parameter T.
```
List<T> res = fem.query( tableClass, sql);
```
It is also made possible to return an element of type T, e.g. a table containing only those rows which satisfy the accluded SQL query. 
```
T res = fem.singleResultQuery( tableClass, sql );
```
In the unparametrized methods, specified for each kind of actual type (long or entity) involved, it will appear as such (here as an example we consider a fragment from the method updating the stakes of a given project used in DepositoDati).
```
FinanziamentoEntity finanziamento = fm.singleReturnQuery(FinanziamentoEntity.class, "SELECT f FROM FinanziamentoEntity f WHERE f.progetto =" + idProgetto + "AND f.azienda = '" + agencyName + "'");
```
T is necessarely an entity, as shown in the method of class _DepositoDati_ which return the current funsing of the project:
```
Long stake = fm.singleReturnQuery(Long.class, sql);
```
A method is also presented for checking whether the update or delete operation was successful, by exploiting the number of rows affected by the attempt to execute the query on the table of type Class<T>:
```
 int res = fem.queryExecuteQuery( sql);
 fem.close();
 if( res < 0 )
      System.out.print("DELETE OR UPDATE FAILED \n");
return res;
```
# FundracingEntityManager
![FundracingEntityManager class](https://github.com/guidogagl/LSMDB/blob/master/img/FundracingEntityManager.jpg)


Class _FundracingEntityManager_ works through a reference of class _EntitityManager_ in order to handle entities in a persistent way and to perform CRUD operations and queries on the database, through parametrized <T> methods. 

In the overall scheme of the applications, _FundracingEntityManager_'s methods are invoked in the scope an overlying instance of class _FundaracingManager_, which shares with these class methods which have the same signature, but whose only responsability is to invoke class _FundracingEntityManager_'s methods.

In the constructor of the class, an instance of EntityManagerFactory is employed in order to initialize the private attribute of the class _EntitityManager_. Moreover, alerts coming from the _Hibernate_ console are disabled. 

```
java.util.logging.Logger.getLogger("org.hibernate").setLevel(Level.OFF);
em = emf.createEntityManager();
```
It is also provided a method for closing the entity manager, so that it may release its persistence context and the other resources.

```
if( em != null ) em.close();
```

It is also presented a method to check whether the _EntityManager_ object was set up. If the check fail, the query and CRUD enabling methods do not go further with their functionalities. This is way the method - present also in class _FundracingManager_ - that checks wheter the delete or update had a positive outcome (or if, as example, there were no rows to delete - returns an int.

```
public int queryExecuteQuery(String sql){
```
There are two kinds of queries, regarding wheter it should return an object of type List<T> 
 
```
TypedQuery<T> query = em.createQuery( sql, tableClass );

try {
    T results = query.getSingleResult();
    return results;
    } catch(NoResultException e){
         return null;
        }
```
or one of type <T>. 

```
TypedQuery<T> query = em.createQuery( sql, tableClass );

try {
    List<T> results = query.getResultList();
    return results;
    } catch(NoResultException e){
         return null;
         }
```
Let us analyse _FundracingEntityManager_'s method for creating an object of type T starting from an entity of kind T passed as an argument. 

```
public <T> T create( T entity )
```

A method getTransaction() is used to obtain a _EntityTransaction_ object. When method _begin()_ is called on this object, the trasaction begins; method _persist()_ takes the entity instance from Class<T>, passed as an argument of the CRUD methods, and adds it to the context and makes that instance managed. Method _commit()_ is used to commit the transaction immediately.

```
em.getTransaction().begin();
em.persist(entity);
em.getTransaction().commit();
return entity;
```
In case of an update operation, a merge method is used in order to update the entity passed as an argument. The commit is used to bring this modification to the database.

```
em.getTransaction().begin();
T result  = em.merge(entity);
em.getTransaction().commit();
return result;
```

The read operation is overridden, that is two different argument lists are provided in methods having the same signature: method

```
public <T> T read(Class<T> tableClass, String id)
```
is used for fetching an element identified by an identifier _id_ of type String from an object of type _Class<T>_, for example, when in method selectAgency of class FundracingManager the parametric method is used on an instance of class _FundracingEntityManager_:

```
AziendaEntity ret = fem.read(AziendaEntity.class, nomeAzienda);
```
whereas method 
'''
public <T> T read(Class<T> tableClass, int id) 
'''
is invocked for fetching elements identified by an int. The read operation is carried out in a similar manner inside _FundracingEntityManager_'s methods provided for it, with the _type_ of _id_ being the only discriminant:

'''
m.getTransaction().begin();
result  =  em.find(tableClass, id); 
'''

Deletion is handled in a similar way, with a discrimination on the _type_ of the identifier. The mechanism remains the same: 

'''
em.getTransaction().begin();
T old = em.getReference(type, id);
em.remove( old );
em.getTransaction().commit();
return old;
'''
