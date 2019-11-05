# 1 - Tutorial? Non capisco

# 2 - Application Overview

My Fundraicing is an application that allows the users to connect to a network of companies, allowing them to participate in a fundraising program for co-financed projects.

A company that wants to join the network can register itself by pressing the register button and then filling in the registration form, where they are asked for their private informations such as company name, password, address, cap, url of their site and url of the proptio logo.

When the application is launched, the list of the projects in the network is shown to the user inside the NetworkProjects table. After the user has logged in, the table also shows the funding it has made for the various projects. The user can then decide to modify one of its financing, by increasing or decreasing the stake, or to finance a new project.

The user also has the possibility to insert a new project into the network, using the fields below the NetworkProjects table.

The application also allows the user to view the list of messages received from other companies, containing requests of funding for specific projects. The user can then decide to accept a received request, financing the project with the required stake, or to refuse it.

The user also has the possibility to send a new message to a company, asking it to finance one of its project with a certain stake, specified in the message.

# 3 - Actors and Requirements
--- manca la parte degli attori?

## Non-functional requirements

The system has to performs, every 15 seconds, the following operations:

**(i)** Real-time fetching of the projects insered in the network by all the agencies and consequential update of the personal project table

**(ii)** Real-time fetching of the requests received by the agency that logged in and their insertion in the message table

**(iii)** Real-time fetching of new agencies subscribed in the network 

## Functional requirements

The system has to allow the users to carry out basic functions such as:

**(i)** to login

**(ii)** to read or insert projects, request messages or companies

**(iii)** to accept or refuse request messages

**(iv)** to update,delete a project if it's the owner or delete its stake on it if it's not

The fundracing application has to manage several projects, with relative informations, insered by a network of agencies

# 4 - UML Diagram of Use Cases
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

# 5 - UML Diagram of Analysis Classes
![JPA Diagram](https://github.com/guidogagl/LSMDB/blob/master/img/JPAdiagram.png)

# 6 - ER Diagram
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


## Database Implementation (JPA)

![JPA ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/JPA_ER_Diagram.png)

### jpaEntities Package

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


### jpaConnect Package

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

