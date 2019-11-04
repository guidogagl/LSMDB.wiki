# Overview


My Fundraicing is an application that allows the users to connect to a network of companies, allowing them to participate in a fundraising program for co-financed projects. 

A company that wants to join the network can register itself by pressing the register button and then filling in the registration form, where they are asked for their private informations such as company name, password, address, cap, url of their site and url of the proptio logo.

When the application is launched, the list of the projects in the network is shown to the user inside the NetworkProjects table. 
After the user has logged in, the table also shows the funding it has made for the various projects.
The user can then decide to modify one of its financing, by increasing or decreasing the stake, or to finance a new project.

The user also has the possibility to insert a new project into the network, using the fields below the NetworkProjects table. 

The application also allows the user to view the list of messages received from other companies, containing requests of funding for specific projects. 
The user can then decide to  accept a received request, financing the project with the required stake, or to refuse it. 

The user also has the possibility to send a new message to a company, asking it to finance one of its project with a certain stake, specified in the message.

## Requirements


### Non-functional requirements

The system has to performs, every 15 seconds, the following operations:

**(i)** Real-time fetching of the projects insered in the network by all the agencies and consequential update of the personal project table

**(ii)** Real-time fetching of the requests received by the agency that logged in and their insertion in the message table

**(iii)** Real-time fetching of new agencies subscribed in the network 


### Functional requirements

The system has to allow the users to carry out basic functions such as:

**(i)** to login

**(ii)** to read or insert projects, request messages or companies

**(iii)** to accept or refuse request messages

**(iv)** to update,delete a project if it's the owner or delete its stake on it if it's not

The fundracing application has to manage several projects, with relative informations, insered by a network of agencies

# How to use the application


At the opening, the application shows the interface as represented in the Fig. 1.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/StartingInterface.JPG)
*Fig. 1: The picture represents the interface tha will appear to the user at the opening
of the application*

A user can register on the network by pressing the 'Registration' button, filling in the registration form with their information and finally clicking the Submit button, as shown in Fig. 2. The user can also close the registration form at any time by clicking on the corresponding Discard button.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/Registration.JPG)
*Fig. 2: The picture shows the registration form that appears to the user after pressing the Register button*


The user can access to its private informations by inserting its credentials (username and password) and clicking on the 'Login' button.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/Login.PNG)
*Fig. 3: The picture represents an example of login, using the credentials of the Ecord agency*


After a successfull login, the text fields and buttons become active and within the 'NetworkProjects' and 'MessagesReceived' tables the user can see its information. In particular, the first table shows the various data related to the projects in the network: the total budget, required to start the project; the progress, which represents the percentage of the funding received over the total budget; the name of the project; the project owner and the stake invested in that project by the company that logged in. 
The second table shows all the messages received by the agency that logged in. (Fig. 4)

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/AfterLogin.PNG)
*Fig. 4: The picture represents an example of how the interface will appear after a successfull login*

 
If the user wants to insert a new project in the network, it must specify the description, the project name and the total budget, and then click the 'Insert' button as shown in the Fig. 5.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/BeforeInserting.PNG)
*Fig. 5: The picture represents an example of insertion of a new project*


After the insertion of a new project, it will appear in the NetworkProjects table as shown in the figure Fig. 6.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/AfterInsertion.PNG)
*Fig. 6: The picture represents how the interface will appear after inserting a new project*


When the user wants to delete one of its project, it has to click on the corresponding row of the 'NetworkProjects' table and then the 'Delete' button as in the figure below. If the user tries to delete a project of which he is not the owner, but for which he had made a financing, the click of the 'Delete' button will only cause the reset of its stake for it. If the user wants to delete a project that is not its own and for which it has not made any financing, an alert window will be displayed.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/DeleteProject.PNG)
*Fig. 7: The picture represents how the interface will appear before deleting a project*


If the user wants to update its stake for a project, it has to click on the corresponding row of the table, inserts the new stake, and then clicks the 'Update' button, as in Fig. 8.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/UpdateStake.PNG)
*Fig. 8: The picture represents how the interface will appear before updating a stake*


For both messages and projects, by clicking on the corresponding row in the table the description will appear in their corresponding 'Description' text field .
As shown in the Fig. 9 and in the Fig. 10.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/DescriptionMessage.PNG)
*Fig. 9: The picture represents how the interface will appear after clicking on a row of the Messages Received table*

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/DescriptionProject.PNG)
*Fig. 10: The picture represents how the interface will appear after clicking on a row of the NetworkProjects table*


Finally, a user can accept or reject a message received from another company and send a new one. 
By selecting the row of the table 'MessagesReceived' and pressing the button 'Accept', the user agrees to make a new financing equal to the value of the stake expressed in the message. The images below show the application interface before and after pressing the 'Accept' button.


!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/BeforeAccepting.PNG)
*Fig. 11: The picture represents how the interface will appear before accepting a received message*



!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/AfterAccepting.PNG)
*Fig. 12: The picture represents how the interface will appear after accepting a received message*


The user can decide to refuse a received message by selecting the corresponding row of the table and pressing the 'Refuse' button.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/DeleteMessage.PNG)
*Fig. 13: The picture represents how the interface will appear before deleting a received message*

Finally, the user can send a new message to a company by entering a text, a stake and the id of the project to which the message refers, in their corresponding fields, and selecting the company receiving the message, Fig. 14.

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/SendMessage.PNG)
*Fig. 14: The picture represents how the interface will appear before sending a new message*



# Use Case


![archetture diagram](https://github.com/guidogagl/LSMDB/blob/master/img/useCaseDiagram.png)


The main actor of the application is an agency chief. The application provides to the user six different main functionalities:

**1)Login** The user can, by inserting the username and password, confirm its identity and access to private informations

**2)Registration** By filling in a predeterminated form, the user can register its agency inside the network and from now on have an active part in financing other projects and receive founds for its own

**3)Browse Agencies** The agencies in the database will be browsed and visualized in the specific field by the user

**4)Browse Projects** The chief agency will see, in a table, all the projects browsed and previously inserted by the companies part of the network. If it's interested, by clicking a row, it will automatically receive additional informations, namely 
the description and the stake insered until then, and also it can update the stake of a project or delete the projects itself,if it's the owner of it, or just the investment made, if it's not.

**5)Add Project** The user can insert a new project requiring founds to start, and it will automatically be seen in the table.

**6)Add Request** The user can ask to other agency chiefs present in the network to fund one of its projects. That request will be automatically be seen by the receiver.

**7)Browse requests** The chief agency will see, in a table, all the requests made to it, after browsing them. If it's interested, by clicking a row, it will automatically receive the additional information of the description, and also it can accept or decline
 the request.



## Class Diagram

![MySQL Diagram](https://github.com/guidogagl/LSMDB/blob/master/img/MySqlDiagram.jpg)
![JPA Diagram](https://github.com/guidogagl/LSMDB/blob/master/img/JPAdiagram.png)
![KV Diagram](https://github.com/guidogagl/LSMDB/blob/master/img/KVDiagram.png)




## Database Modeling
The ER schema in the figure shows the relational structure of the database implemented by the Mysql server of the application.
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/ER.png)

This structure is implemented through the use of four tables
- **Azienda**
- **Progetto**
- **Finanziamento**
- **Messaggio**

illustrated in detail in the model below
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/er_details.png)

Below are the four tables with detailed explanations of their fields.

### Azienda
- **nomeAzienda** - primary key, each company is supposed to have a different name.
- **urlLogo** - represents the reference (relative or absolute) to the company logo that is displayed in the application.
- **urlSito** - represents the reference to the company's website.
- **indirizzo** 
- **cap**
- **password** 

### Progetto
- **id** - primary key, uniquely identifies the project in the database
- **nome** - name of the project. It is assigned by the company that creates it ( there may be several projects with the same name )
- **budget** - sum of money that the company that creates the project wants to obtain through the application to finance the entire project.
- **descrizione** - description of the project
- **azienda** - name (companyName) of the company that created the project.

### Finanziamento
- **id** - primary key, uniquely identifies the funding in the database.
- **budget** - amount of money that the financing company has decided to invest in the financed project.
- **azienda** - name (nameCompany) of the company that created the financing.
- **progetto** - identification ( id ) of the project to be financed

### Messaggio
- **id** - primary key, uniquely identifies the message in the database.
- **mittente** - name of the company (companyName) that writes (creates) the message.
- **destinatario** - name of the company (companyName) receiving the message.
- **progetto** - identification ( id ) of the project for which you intend to apply for funding through the message.
- **stake** - the amount of money required to finance the project that is the subject of the message.
- **data** - date the message was sent.



# Database Implementation (JPA)

![JPA ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/JPA_ER_Diagram.png)


## jpaEntities Package

An Entity represents a table that is saved into the database and each instance of an Entity represents a row of that table. 
Within our application, in the jpaEntities package (backend package), there are 4 classes: AziendaEntity, FinanziamentoEntity, MessaggioEntity e ProgettoEntity. 
For each Entity we have decided to use unidirectional relationships, instead of bidirectional, in order to optimize the use of client-side memory. The 1:N relationships in our database have been translated using the @ManyToOne notation. In this way is possible to map a foreign key in the child entity, so that it has a reference to the parent entity.
You can find @ManyToOne annotations in the Entities FinancingEntity, MessaggioEntity and ProgettoEntity.

In the FinancingEntity class you can find a foreign key that refers to the primary key of the 'progetto' table. In this case there are situations, when you want to access a project, in which you are not interested in the funding made on it. For this reason we prefer to make an additional call to the 'funding' table in the database, using the project_id field, when we want to go back to the funding for the specified project, rather than maintaing in the memory the list of funding for each project. 

In ProgettoEntity the @ManyToOne annotation allows you to create a foreign key related to the primary key of the 'azienda' table, so as to translate the relationship 1:N between the tables 'azienda' and 'progetto'. in this case we have decided to use a unidirectional relationship to avoid having to create, within AziendaEntity, a list containing all the projects created by the company. For our purposes, in fact, every time we want to get all the information about a company, we are not also interested in getting the list of projects created by it. 
Instead of using such a list, which would slow down performance in terms of client-side memory if the company has created many projects, we prefer to make an extra access to the database whenever we want to know if a particular project belongs or not to a specific company.

Finally, MessaggioEntity contains three external keys, one relating to the sender company, one relating to the receiving company and one relating to the project for which financing is being requested. For the purposes of our application it is not necessary to let companies know which messages are sent, so there is no need to keep this information in memory. 
With regard to the messages received from each company, to get the list, we should still access the database and get, in addition to the desired list, all the other information about the company (useless for updating the table Message Table). So we prefer to access the database, using the name of the company that has logged in, rather than bring with us unnecessary information and update it constantly.

Finally, within the ProjectEntity table, we do not need to keep the list of all messages sent for each project. This is because when, for example, we need to show the information about each project in the ProjectsTable table, we are not interested in the messages sent for each project.


## jpaConnect Package

The JPA Connect package consists of three classes: DepositoDati, FundracingEntityManager and FundracingManager and, together with the jpaEntities package, forms the backend of our application.


**1)FundracingEntityManager**

Within this class is created an object type EntityManager, which allows you to insert and remove instances of persistent entities, find entities using their primary key and query the various entities. Functions have also been implemented that allow the various CRUD operations to be performed, using Template classes both as the function's return value and as the type of arguments that are passed to the function itself.
In this way it is possible to define generic CRUDs, which can be used for any entity, without the need to create a specific function for each entity. An example of a CRUD operation is shown in the following portion of code (Create operation).


```
public <T> T create( T entity ){
        if( entity == null || em == null)
            return null;

        try {
            em.getTransaction().begin();
            em.persist(entity);
            em.getTransaction().commit();
            return entity;
        } catch(Exception ex){
            ex.printStackTrace();
            return null;
        }
    }
```

In this example, the function argument represents the Entity we want to save in our database. 
Also in the case of the update function the argument that is passed is the Entity on which we want to make changes.

In the case of the read and delete functions, in addition to the id of the Entity that we want to read or delete, we must also pass as argument of the function the type of the class related to the Entity on which we want to perform the operation. This is in fact requested by the find() function, which returns a object belonging to the same class as the one specified as first argument and having as id the value specified as second argument, and by the function getReference(), used during the delete operation.


```
public <T> T read(Class<T> tableClass, int id) {
        if (em == null)
            return null;

        T result = null;

        try {
            em.getTransaction().begin();
            result  =  em.find(tableClass, id);
        } catch (Exception ex) {
            ex.printStackTrace();
        } finally {
            em.getTransaction().commit();
            return result;
        }
    }
```

There are also functions that allow you to query and return both a list of objects (all belonging to the class specified as the argument of the function) and a single object. The scheme used is as follows:


```
check if EntityManager initialisation was successful (through isSetup() method)
if successful:
      create query on Entity Manager reference and save the result
      if NoResultException exception thrown, return null
      return the result

```


Private attributes:
- **em:EntityManager**


Public methods:
- **FundracingEntityManager(EntityManagerFactory emf)** - constructor of the class
- **isSetup():Boolean** - checks if the EntityManager was created correctly or not
- **close():void** - closes the EntityManager
- **query( Class<T> tableClass, String sql):<T> List<T>** - it executes the query passed as the second argument of the function on an entity whose class is specified as the first argument of the function. The use of the Template classes allows you to use the same function on entities belonging to different classes
- **singleResultQuery( Class<T> tableClass, String sql):<T> T** - it has the same role as the class described above but returns a single result
- **queryExecuteQuery(String sql):int** - allows you to run update queries
- **create( T entity ):<T> T** - create operation. Inserts in the database the Entity passed as argument of the function
- **update(T entity):<T> T** - update operation. It modifies the Entity passed as argument of the function
- **read(Class<T> tableClass, String id):<T> T** - It reads the Entity whose class type is passed as the first argument of the function and whose id is passed as the second argument of the function (literal id)
- **read(Class<T> tableClass, int id):<T> T** - It reads the Entity whose class type is passed as the first argument of the function and whose id is passed as the second argument of the function (numeric id)
- **delete(Class<T> type, int id):<T> T** - It deletes the Entity whose class type is passed as the first argument of the function and whose id is passed as the second argument of the function (numeric id)
- **delete(Class<T> type, String id):<T> T** - It deletes the Entity whose class type is passed as the first argument of the function and whose id is passed as the second argument of the function (literal id)



**2)FundracingManager**

Within this class are created the specific CRUD for each entity of our application (using the functions of the class FundracingEntityManager), such as the operation Create on the AziendaEntity below:

```
public AziendaEntity createAgency(String nomeAzienda,
                        String urlLogo,
                        String urlSito,
                        String indirizzo,
                        Integer cap,
                        String password ){

        AziendaEntity newAzienda = new AziendaEntity();
        newAzienda.setNomeAzienda(nomeAzienda);
        newAzienda.setUrlLogo(urlLogo);
        newAzienda.setUrlSito(urlSito);
        newAzienda.setIndirizzo(indirizzo);
        newAzienda.setCap(cap);
        newAzienda.setPassword(password);

        fem = new FundracingEntityManager(factory);
        if(fem == null){
            System.out.print("Impossibile costruire connessione con il database");
            return null;
        }

        AziendaEntity ret = fem.create(newAzienda);

        fem.close();

        if (ret == null)
            System.out.print("Elemento non trovato nel database");

        return ret;
    }
```

It also handles any errors that may occur during the execution of the functions implemented in the class FundracingEntityManager following the schema below.

```
create an instance of FundracingEntityManager and assign it to the 'fem' variable
if creation not successful (isSetup returns false)
	return null
operate the fem function
close the connectionr
return the result

```

Private attributes:
- **factory:EntityManagerFactory**
- **fem:FundracingEntityManager**


Private methods:
- **select(Class<T> classTable, int id):<T> T** - it performs the operation of reading on the entity whose class and id are passed as argument to the function
- **update(Class<T> classTable, int id, T newEntity):<T> T** - It modifies the entity whose class and id are passed as first two arguments of the function with the entity passed as third argument of the function
- **delete(Class<T> classTable, int id):<T> T** - It deletes from the database the entity whose class and id are passed as argument of the function
- **create(T entity):<T> T** - It inserts into the database the entity passed as argument of the function
- **setup():void** - it creates the EntityManagerFactory


Public Methods:
- **FundracingManager()** - constructor of the class. It calls up the isSetup() function
- **isSetup():Boolean** - It checks if the EntityManagerFactory was created correctly or not
- **query(Class<T> tableClass, String sql ):<T> List<T>** - It executes the query() function of the class FundracingEntityManager
- **executeUpdateQuery( String sql ):int** - It executes the queryExecuteQuery() function of the class FundracingEntityManager
- **singleReturnQuery(Class<T> tableClass, String sql ):<T> T** - It executes the singleReturnQuery() function of the class FundracingEntityManagerqueryExecuteQuery() of the class FundracingEntityManager
- **exit():void** - it closes the EntityManagerFactory

Methods that allow you to apply CRUD operations on the AziendaEntity:
- **createAgency(String nomeAzienda, String urlLogo, String urlSito, String indirizzo, Integer cap, String password ):AziendaEntity**
- **deleteAgency(String nomeAzienda):AziendaEntity**
- **selectAgency(String nomeAzienda):AziendaEntity**
- **updateAgency(String nomeAzienda, AziendaEntity newAzienda):AziendaEntity**

Methods that allow you to apply CRUD operations on the FinanziamentoEntity:
- **createFinanziamento(Integer budget, AziendaEntity azienda, ProgettoEntity progetto):FinanziamentoEntity**
- **deleteFinanziamento(int id):FinanziamentoEntity**
- **updateFinanziamento(int id, FinanziamentoEntity newFinanziamento):FinanziamentoEntity**
- **selectFinanziamento(int id):FinanziamentoEntity**

Methods that allow you to apply CRUD operations on the MessaggioEntity:
- **createMessage(String _testo, int _stake, Date _data, AziendaEntity _mittente, AziendaEntity _destinatario, ProgettoEntity _progetto):MessaggioEntity**
- **deleteMessaggio(int id):MessaggioEntity**
- **updateMessaggio(int id, MessaggioEntity newMessaggio):MessaggioEntity**
- **selectMessaggio(int id): MessaggioEntity**

Methods that allow you to apply CRUD operations on the ProgettoEntity:
- **createProject(String nome, Integer budget, String descrizione, AziendaEntity azienda):ProgettoEntity**
- **deleteProject(int id):ProgettoEntity**
- **updateProject(int id, ProgettoEntity newProgetto):ProgettoEntity**
- **selectProject(int id):ProgettoEntity**



**3)DepositoDati**

DepositoDati fornisce un insieme di metodi dipendenti dall'applicazione per interrogare il database e restituire al front-end le informazioni di cui ha bisogno. Per fare ciò utilizza un'istanza della classe FundracingManager. Lo schema seguito è il seguente:

```
create a FundracingManager object
if creation not successful(isSetup returns false)
	return null
execute the query or the CRUD operation
close the connection
return the result
```

It has the same attributes and methods as the DepositoDati class of the mysqlConnect package.






## JPA Tutorial

[JPA Tutorial](https://github.com/guidogagl/LSMDB/blob/master/JPA_Tutorial.pdf "JPA Tutorial Presentation PDF")

# Feasibility study (LevelDB)

[Feasibility study](https://github.com/guidogagl/LSMDB/blob/master/FeasibilityStudy.pdf "Feasibility study Presentation PDF")

# Database Implementation (LevelDB)

## lvDbConnect Package

The lvDbConnect package consists of two classes: Connect and DepositoDatiLevelDb.
These classes allow you to create and close a connection with a key-value database, write information into it, read it and delete it.
Within a key-value database, instances are represented in the following form:

$entity_name:$primary_key_value:$attribute_name = $value


**1)Connect**

Within this class are managed the operations of opening and closing the database LevelDB, in addition to the operations of reading, writing and deleting instances.


```
public Connect(){
    	 options.createIfMissing(true);
        try {
            db =  factory.open( new File("levelDbStore"), options);
        } catch (IOException e) {
            e.printStackTrace();
            db = null;
        }
    }
```

This code allows you to use the default configurations of LevelDB and, following its execution, in the home folder of the project, will be created a folder called "levelDbStore", in which the keys and values will be saved in files with the extension .sst.
Write Batches are used for writing operations to the database, which allow you to perform atomic operations (this means that or the operations are not performed or they are performed completely and in the same order in which they were requested).
Writing operations are as follows:

```
creating the Writing batch
creation of instances to be stored on the batch
inserting instances into the batch
batch execution
```

For the reading operations, instead, a snapshot is used, which stores the status of the database at a certain moment, to avoid inconsistent readings due to the update operations that are made by the threads on the database. The reading of the instances stored in the database is done thanks to the use of the Iterator.
Within the readEntity function the Iterator is started from the pair $entity_name:$primary_key_value, where the name of the entity and the value of the primary key are passed as arguments to the function. The Iterator allows you to scroll through the list of key-value pairs stored in the database and corresponding to the required search parameters, until an entity with a name different from the required one is reached or the last instance of the database is reached. The following readEntity function returns a list containing all the key-value pairs required if they are present in the database, otherwise it returns an empty list.


```
public List<Vector<String>> readEntity(String entityName, String primaryKey){
       
        ReadOptions ro = new ReadOptions();
        ro.snapshot(db.getSnapshot());

        DBIterator keyIterator = db.iterator();
        keyIterator.seek(bytes( entityName + ":" + primaryKey ));

        Vector<String> entity = new Vector<String>();
        if( primaryKey != null )
            entity.add(primaryKey); 

        List<Vector<String>> resultSet = new ArrayList<Vector<String>>();
        try {
            while (keyIterator.hasNext()) {
                String stored_key = asString(keyIterator.peekNext().getKey()); 
                String[] keySplit = stored_key.split(":"); 

                if( !keySplit[0].equals(entityName) ){
                    resultSet.add(entity);
                    break;
                }

                if( keySplit[1].equals( primaryKey )  ){
                    entity.add( asString( db.get( bytes( stored_key ) ) ) );
                    keyIterator.next();
                } else
                    break;

            }

            if( resultSet.isEmpty() && (entity.size() > 1) )
                resultSet.add(entity);

        }catch(Exception e) {
        	e.printStackTrace();
        }
    	finally {
    		try {
	            keyIterator.close();
	            ro.snapshot().close();
    		}catch(IOException e) {
    			e.printStackTrace();
    		}
        }

        return resultSet;
    }
```

At the end of the operation, the Iterator and the snapshot are closed.
Finally, the clearEntity function allows you to delete from the database all instances corresponding to a given entity_name, specified as a function parameter.


Private attributes:

- **options: Options**
- **db: DB**


Public Methods:

- **isSetup():Boolean** - it checks whether the connection to the database was successful or not
- **Connect()** - creates the connection to the database
- **close():void** - closes the connection with the database
- **clearEntity(String entityName): void** - deletes from the database all the key-value pairs that present as entityName the value passed as argument of the function
- **writeEntity(String entityName, Vector<String> attributes, Vector<String> values): void** - writes into the key-value database instances using the parameters passed as arguments to the function
- **readEntity(String entityName, String primaryKey): List<Vector<String>>** - It returns all key-value pairs whose entity_name and primary_key values are equal to those passed as the argument to the function



**2)DepositoDatiLevelDb**

DepositoDatiLevelDb extends the class DepositoDati, belonging to the jpaConnect package. This class has functions that allow you to update the content of the cache by picking up the information from the database (thus using the functions of the class DepositoDati) and others that return the information in the cache instead.
The first type of functions reflect the following scheme:


```
get the information from the database
clear the cache
update the cache
```


Private attributes:

- **conn:Connect**
- **agencyAtt:Vector<String>**
- **projectsAtt:Vector<String>**
- **messageAtt:Vector<String>**


Private Methods:
- **createConnection():Boolean** - it checks whether the connection to the database was successful or not
- **getEntityFromLevelDb(String EntityName, String entityID ):Vector<String>** - returns the list of instances present in the cache with the value of Entity name and Primary Key equal to those specified as a function parameter
- **DepositoDatiLevelDb()** - class constructor, initializes the vectors agencyAtt, projectsAtt and messageAtt with the names of the attributes of the various entities
- **getAgency(String agencyName):Vector<String>** - it returns cached information about the company whose name is specified as a function parameter
- **getAgency(String agencyName,String password):Vector<String>** - returns an empty vector in the case in which a company with the name and value of the password specified as argument of the function are not present in the cache, otherwise returns the information of the specified company
- **insertAgency(Vector<String> val):void** - it inserts the company in the database
- **getListAgency():List<String>** - returns the list of agencies in the database and updates the related information in the cache
- **getProjects(String agencyName):List<RowTableProjects>** - returns the list of projects (having as owner the company whose name is specified as a function parameter) that are present in the database and updates the related information within the cache
- **getProjectsWithoutStake():List<RowTableProjects>** - returns the list of all projects in the database with their progress and updates the information in the cache
- **getProject(int idProgetto):List<Vector<String>>** - returns information about the project whose id is passed as an argument of the function that are present in the cache
- **getProgress(int id_progetto):double** - returns the value of the progress relative to the project whose id is passed as the function's argument. To do this, the function uses the information in the database
- **getDescriptionProject(int id_project):String** - returns the description, present in the cache, relative to the project whose id is passed as argument of the function
- **iAmOwner(int projectId,String agencyName):boolean** - returns true if the company, whose id is passed as function parameter, is the company owner of the project whose id is passed as function parameter, otherwise it returns false. The function uses the information present in the database
- **getSommaStakes(int selectedProjectID):int** - returns the sum of the funding received by the project whose id is passed as argument to the function. This information is taken from the cache
- **getMessages(String agencyName):List<RowTableMessage>** - returns from the database the list of messages having as receiver the company whose name is passed as argument of the function and updates the related information in the cache
- **getDescriptionMessage(int id_message):String** - returns the description present in the cache and relative to the message whose id is passed as argument of the function
- **getAgencyBasic(String agencyName, String password, boolean withPassword):Vector<String>** - if the withPassword value is true it returns from the database all the information related to the company whose name and password are passed as argumento to the function. If the withPassword value is false it returns from the database the information of the company whose name is passed as argument to the function


# Software Architecture

### Software Architecture-MySQL

![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureMySQLMulti.png)

The application has been designed as a multi-client application. Each company leader has the possibility to launch its own application, which will connect independently with the server side, or the database.
The program can be divided into 3 macro-components: front-end, middleware and backend.

The front-end is the part of the program visible to the user and with which he can interact, members of this level are all classes that make up the applicationFront package, so for short:
- **Fundracing** : the main class, in which all objects that will be displayed are instantiated
- **TableMessage** : the class that configures the message table
- **TableProject** : the class that configures the project table
- **RegistrationForm** : the class that manages the frame that opens when you click the button to register

The middle layer is, as the name suggests, an intermediate layer between the front-end and the back-end; represented by the applicationMiddle package, it provides utilities at the top level and at the same time uses layer functionality lower. This level is composed by the classes:

- **RowTableMessage** : Java construct needed to build the message table
- **RowTableProject** : Java construct necessary for the construction of the table of projects
- **Interface** : positions the elements within the graphical user interface visible to the user
- **Gestore** : component that has the task of periodically updating the two tables (Projects Table and Message Table) and the drop-down menu containing all the companies enrolled in the network


The backend is the "lower" level, which has the ability to create a connection with the database and use it to interact with the database itself through the execution of queries.
The mysqlConnect package consists of the following classes:

- **Connect** : creates the connection and performs the operations with the database 
- **DepositoDati** : uses the Connect class functionality to offer functions that can be called from higher levels, so that they can relate to the database


### Software Architecture-JPA

![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureJPAMulti.png)

The software architecture-jpa shares with the software architecture-mysql both the fact of being multi-client and the three-level structure (front end, middleware and backend) whose two out of three are identical (front end and middleware). What distinguishes them is the backend level.
In this case, in fact, the backend, although it has the same task, is made up of the following packages:

- **JpAEntities** : is a software abstraction of the tables that make up the database, and as such has a class for each of the tables themselves
- **JPAConnect** : uses the structure provided by the JPAEntities package to interact with the database


### Software Architecture-KeyValue

![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureKVMulti.png)


The software architecture, based on the JPA software architecture, fully shares the division into levels and the packages that make up each level. What distinguishes the two architectures is the additional package that makes up the layer
backend package, namely the lvDBConnect package, which manages the KeyValueDataBase.
The classes that make up this package are:

- **Connect** : opens the connection with the levelDBStore and provides the operations to interact with it
- **DepositoDatiLevelDb** : extension of the class DepositoDati present in the JPAConnect, in addition to being able to use its functionality, it offers additional functions that allow the higher level to obtain and write information on the cache




## Class Modeling

### Class Diagram

<a href="https://github.com/guidogagl/LSMDB/blob/master/img/classDiagramMySQL.pdf" class="image fit" blank="" type="application/pdf"><img src="https://github.com/guidogagl/LSMDB/blob/master/img/classDiagramMySQL.png" alt=""></a>


### ApplicationFront Package

The classes have been implemented using the Java programming language.
The software mechanism developed offers the user an interactive interface through which he can "work" within the network of companies.
The Front End is composed of 3 classes:

**1)Fundracing**

It is the main class of the application, it instantiates all the entities necessary for the correct functioning of the interface and inserts them into the scene.

```
Group root = new Group(tf_companyName,tf_password, login, table_title, table, description,
				name_project, total_budget, insert, delete, iv1, stake, update, 
				name_agency, address_agency, site_agency,l_agencyName,l_password, table_message, l_stake, l_description, l_total_budget,
				l_project_name, messages_received, accept, refuse, l_description_message, description_message, stake_message, project_message,
				l_stake_message, l_project_message, send, choice_agency, message_receiver);
		
	Scene scene = new Scene(root, 1300,650);
        stage.setTitle("My Fundracing Project");
        stage.setScene(scene);
        stage.show();
```

Public Methods

- **start(Stage stage): void** - method that allows the application to be started.
- **main(String[] args): void**
- **selectTableRow():void** - the function uses a handler, able to detect the selection of a row table, in order to return the information contained in that row
- **selectTableMessages():void** - the function uses a handle, able to detect the selection of a row table, in order to return the information contained in that row
- **inizializeChoiceBox(): void** - the function initializes the drop-down menu with the list of companies in the database

**2)TableProjects**

This class builds the table of the application that will show all the projects entered by the various companies in the network.
It is a typical Java construct that has both a constructor in which all columns are initialized and a function that allows you to update the content visible within the table itself.


Private attributes:
- **projectsList:ObservableList<RowTableProjects>** - This attribute represents a list containing all the rows in the table.

Public Methods:
- **TableProjects()** - class constructor, inizializes the table columns and then adds them to the table
- **updateProjects(List<RowTableProjects> projects):void** - This function clears all the content of the table and replaces it with the informations stored in the List passed as argument.

**3)TableMessage**

Specular of TableProject but for messages, it is the table of the application that will show all the requests for financing received from the company that has logged in.
It also has a constructor in which all the columns are initialized and a function that updates the contents of the table

Private attributes:

- **messagesList: ObservableList\<RowTableMessage>**
This attribute represents a list containing all the rows in the table. 

Public methods:

- **TableMessage()** - class constructor, inizializes the table columns and then adds them to the table
- **updateMessages(List\<RowTableMessage> messages):void** - This function clears all the content of the table and replaces it with
the informations stored in the List passed as argument.



**4) RegistrationForm**

The main purpose of the RegistrationForm class is to provide the user with a mechanism for registering with the network of companies. During registration, the user is asked for all the information concerning his company, such as name, address, cap, etc.
Checks are performed on all the inserted data before allowing the insert, that is:


- The agency musn't already be enrolled with the same business name in the network.
- The content of the fields _password_ and _confirm module password_ must be the same(inside the registration form is provided the possibility to enter the password without making visible the individual characters).
- The CAP must have only numerical values.
- All fields must be filled before submitting the form.

The _submit_ button is associated with the mechanism to check whether the information provided in the registration form is correct against the above criteria. Depending on the violation detected, warning messages appear.
The _discard_ button simply closes the window.

Public attributes:
- **deposito:DepositoDati**
- **nameAgency:JLabel**
- **address:JLabel**
- **ZIP:JLabel**
- **password:JPasswordField**
- **confirm_password:JPasswordField**
- **name_field:JTextField**
- **address_field:JTextField**
- **ZIP_field:JTextField**
- **url:JTextField**
- **insertPassword:JLabel**
- **insertUrl:JLabel**
- **urlLogo:JLabel**
- **urlLogo_field:JTextField**
- **submit:JButton**
- **discard:JButton**

Public Methods:
- **RegistrationForm(DepositoDati deposito)** - class constructor, specifies the operation of the Submit and Discard buttons



### ApplicationMiddle Package

The classes have been implemented using the Java programming language.
The 'Middle Layer' includes all those classes that provide support for front end classes, but without interacting directly with the user.
These are the classes that interface directly with the backend.

Specifically, the classes of Middle Layer are:

**1) RowTableProject**

This is a typical Java construct imitating the structure of the columns of the table of projects. The private fields represent the content of the various columns of the TableProgects table. In addition to the constructor, in which these private fields are initialized, there are also get methods necessary for filling the table


Public attributes:

- **id_project:SimpleIntegerProperty**
- **nome:SimpleStringProperty**
- **progress:SimpleStringProperty**
- **budget:SimpleIntegerProperty**
- **stake:SimpleIntegerProperty**
- **azienda:SimpleStringProperty**

Each attribute is a column in the table.

Public methods:

- **RowTableProjects(int ID_Project, String name_project, String progress, int total_budget, int stake, String name_owner)** - class constructor, it converts the attribute passed as argument in SimpleXProperty, where X is the type of the argument
- **getId_project():Integer** - returns the private field 'id_project' of the class
- **getNome():String** - returns the private field 'nome' of the class
- **getProgress():String** - returns the private field 'progress' of the class
- **getBudget():Integer** - returns the private field 'budget' of the class
- **getStake():Integer** - returns the private field 'stake' of the class
- **getAziendaMessaggio():String** - returns the private field 'azienda' of the class


**2)RowTableMessages**

This is the symmetrical class of RowTableProject but for messages. Even this class has a constructor in which are initialized all the private fields, each related to a column of the TableMessage table, and the get methods used to fill the table.


Public attributes:

- **id:SimpleIntegerProperty**
- **id_project:SimpleIntegerProperty**
- **data:SimpleStringProperty**
- **mittente:SimpleStringProperty**
- **destinatario:SimpleStringProperty**
- **messaggio:SimpleStringProperty**
- **stake:SimpleIntegerProperty**

Each attribute is a column in the table.

Public methods:

- **RowTableMessage(int id, int id_project, String data, String mittente, String destinatario, String messaggio,
	int stake)** - class constructor, it converts the attribute passed as argument in SimpleXProperty, where X is the type of the argument
- **getId():int** - returns the private field 'id' of the class
- **getId_project():int** - returns the private field 'id_project' of the class
- **getData():String** - returns the private field 'data' of the class
- **getMittente():String** - returns the private field 'mittente' of the class
- **getDestinatario():String** - returns the private field 'destinatario' of the class
- **getMessaggio():String** - returns the private field 'messaggio' of the class
- **getStake():int** - returns the private field 'stake' of the class


**3) Interface**

The Interface class takes care of the entire graphic component of the interface. It has a constructor that takes in input all the fields created in the class Fundracing and positions them inside the scene, setting also possible dimensions and specific characteristics. Also it has a constructor only for the RegistrationForm.


Public Methods:
- **Interface(Button login, TextField tf_companyName, Label table_title, TableProjects table, 
			TextArea description, TextField name_project, TextField total_budget, Button insert, Button delete,
			ImageView iv1, TextField stake, Button update, Label name_agency, Label address_agency, Label site_agency,PasswordField tf_password,
			Label l_agencyName,Label l_password, TableMessage table_message, Label l_stake, Label l_description, Label l_total_budget,
			Label l_project_name, Label messages_received, Button accept, Button refuse, Label l_description_message, TextArea description_message,
			TextField stake_message, TextField project_message, Label l_stake_message, Label l_project_message, Button send,
			ChoiceBox choice_agency, Label message_receiver)**

- **Interface(RegistrationForm form)**


**4) Gestore**

The class Gestore has the purpose of creating a "scheduler" that will update the messages table,projects table and agencies box, every 5 seconds

Private attributes:

- **d : DepositoDati** 
- **tm : TableMessage**
- **tp : TableProjects**
- **cb : ChoiceBox**
- **agencyName : String**
- **timer : Timer = null**
- **task : TimerTask = null**


Public methods

- **GestoreMessaggi(DepositoDati d,TableProjects tp,TableMessage tm,ChoiceBox cb,String agencyName):void** -Initialize all the private fields of GestoreMessaggi inside the constructor

- **startAggiornamentoTabella():void** -create, using the constructs Timer and TimerTask, a "scheduler" that will call every 5 seconds the function aggiornaTabellaMessaggi()

```
timer = new Timer();
task = new TimerTask() 
{
	public void run() 
	{
					
		aggiorna();
					
	}
};
timer.schedule(task, 0, 5000);

```

- **endAggiornamento():void** -stop the "scheduler" previously created

```

{
	timer.cancel();
	timer.purge();
}

```

Private methods

- **aggiorna():void** -retrieve from the database the projects and messages related to the agency, that previously logged in, and also all the agencies, and update all the specific constructs

```

{
	        tp.updateProjects(d.getProjects(agencyName));
		List<RowTableMessage> messaggiDaAggiungere = d.getMessages(agencyName);
		tm.updateMessages(messaggiDaAggiungere);
		if(cb.getValue()==null||cb.getValue().toString().equals("")) 
			cb.setItems(FXCollections.observableArrayList(d.getListAgency()));
}

```




### MysqlConnect Package

The classes are implemented using the Java programming language.


![archetture diagram](https://github.com/guidogagl/LSMDB/blob/master/img/backend_diagram.png)


The two classes of the mysqlConnect package are Connect and DepositoDati.


**1)Connect**

The Connect class has the purpose to hide to the DepositoDati class any information related to the database, so this class realizes the entire back-end level of the application. That's why it only sees the database and it is completely free of everything else. The class provides two public overloaded methods for querying the database. The first makes classic queries through the Statement class, the second prepares queries to make multiple calls efficient through the Prepared Statement class.
The classic way to perform a query in the Connect class is to create the statement, execute the query, fetch the result and close the statement.


```
Statement stmt = conn.createStatement();
stmt.execute(queryString);
ResultSet rs = stmt.getResultSet();

if( numColumns == 0 ) {
	stmt.close();
	return null;
}

List<Vector<String>> fetchedRows =  fetchRows(rs, numColumns);

stmt.close();
return fetchedRows;
```

If the resulting table has no columns, the function provides an optimization avoiding to fetch the result.
Before closing the 'stmt', the fetch of the result is inserted in a list of string vectors, so as not to lose the ResultSets.
The only alternative to fetching results would be to mix middle-layers and back-ends by creating stmts at the DepositoDati level. To avoid this we opted for the following implementation.


```
PreparedStatement pstmt = conn.prepareStatement(queryString);
for(int i=0, j = 1; i < data.size() ; i++, j++) 
	if(StringUtils.isStrictlyNumeric(data.get(i)))
		pstmt.setInt(j, Integer.parseInt( data.get(i) ) );
	else
		pstmt.setString(j, data.get(i));	
pstmt.execute();
if( numColumns == 0 ) {
	pstmt.close();
	return null;
}
ResultSet rs = pstmt.getResultSet();
if( rs == null) {
	pstmt.close();
	return null;
}
List<Vector<String>> fetchedRows =  fetchRows(rs, numColumns);
pstmt.close();		
return fetchedRows;		
```


If you want to make a call with a PreparedStatement statement, Connection recognizes the type of variable to be set through the directive StringUtils.isStriclyNumeric(), for this reason throughout the application must be carried out checks on the types to prevent that by filling in fields corresponding to strings, the user enters numerical values, which would be recognized incorrectly by Connection and would cause errors in the database.


Public Attributes:

- **username : String = root** 
- **password : String = root**
- **SSL : String =  &requireSSL=true**
- **connStr: String**
- **conn : Connection = null**


Private Methods:

- **fetchRows(Result, int) : List<Vector<String>>** - it takes the result set of a query along with the number of columns in the result table and fetches the result on a list, which is then returned by the function


Public Methods:

- **Connect()** - constructor, creates a Connection-type connection with the database and assigns it to the private attribute conn
- **close()** - it closes the connection instantiated by the private attribute conn
- **query(String, int): List<Vector<String>>** - it executes a query passed by argument and returns the result set in a list. The number of columns in the result table is passed as argument
- **query(String, int, Vector<String>): List<Vector<String>>** - method in overload with the previous one that executes a query through a preparedStatement. The data to assign to the prepared statement are passed as argument.


**2)DepositoDati**

DepositoDati provides a set of application-dependent methods to query the database and return to the front-end the information it needs.
The classic method by which DepositoDati interrogates the database is to write the desired query by the user, build an instance of Connect, call a method of Connect and close the connection:

```
 String sql = " SELECT * FROM ANYWHERE ; ";
 Connect conn = new Connect();
 
 List<Vector<String>> result = conn.query(sql, numeroColonneTabellaResult);
 
 conn.close();
```


Private Attributes:

- **conn : Connect = null**



Private Methods:

- **getRowTableProjects(String, Vector<string>):List<RowTableProjects>** - returns the information related to the projects, which will be shown within the table of projects
- **getRowTableMessage(String, Vector<string>):List<RowTableMessage>** - returns the information related to the messages, which will be shown within the table of messages


Public Methods:

- **getProjects(String, Vector<string>):List<RowTableProjects>** - returns information about the projects in the network, calculates the progress and funding invested by the user who logged in (the name of the company logged in is passed as an argument)
- **getMessage(String, Vector<string>):List<RowTableMessage>** - returns all messages received from the user who logged in(the name of the company logged in is passed as an argument)
- **getDescriptionMessage(int):String** - returns the description of the message whose id is passed as an argument to the function
- **getSommaStakes(int):int** - returns the sum of all funding received for the project whose id is passed as an argument to the function
- **getProgress(int):double** - calculates the progress of the project whose id is passed as an argument to the function
- **getProjectsWithoutStake:List<RowTableProjects>** - returns the list of projects in the network, without showing the funding received from each of them
- **insertProject(Vector<String> val): void** - allows you to insert a new project into the database. The values to be inserted are passed as argument to the function
- **iAmOwner(int, String): boolean** - checks if the user who logged in (passed as the function argument) is the owner of the project whose id is passed as the function argument
- **myStake(String, int): Boolean** - checks if the company that logged(whose name is the argument to the function) in has made funding for the project whose id is passed as an argument of the function
- **deleteProject(int):void** - it deletes the project whose id is passed as the argument of the function
- **deleteMessage(int):void** - it deletes the message whose id is passed as the argument of the function
- **getAgency(String, String): Vector<String>** - checks if the company name and password passed as argument are correct and in case of positive outcome returns all company information
- **getDescriptionProject(int): String** - this method returns the description of the project whose id is passed as an argument of the function
- **deleteMyStake(int, String): void** - deletes the funding made by the agency on a project both passed as argument
- **updateStake(int, String, int): void** - The function is passed as arguments the value of the stake, the name of the company, the id of the project to be funded and a Boolean value that if true adds to the stake in the database the one passed as argument, otherwise updates it with that value. If there is no funding from the company for the project, this is created
- **getProject(int): List<Vector<String>>** - returns the informations relative to the project whose id is passed as argument of the function
- **getListAgency(): List<String>** - returns all the agencies in the database
- **insertMessage(Vector<String>):void** - inserts in the database a new message containing the data passed as argument


















