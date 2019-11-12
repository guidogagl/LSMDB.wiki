## Database Implementation (Key-Value)
### Feasibility Study 

We have conducted a feasibility study to decide if it was appropriate to implement, at least partially, our database though key value.

Feasibility Study Presentazione


### Key-Value Bucket

AziendaEntity:Volkswagen:indirizzo=Viale G.R. Gumpert 1, Verona
AziendaEntity:Volkswagen:password=Volkswagen
AziendaEntity:Volkswagen:urlLogo=https://www.stickpng.com/assets/images/580b585b2edbce24c47b2cf2.png

AziendaEntity:Volkswagen:urlSito=https://www.volkswagen.it/it.html

//others

MessaggioEntity:3:testo=Vorremmo un finanziamento per pubblicizzare la nuova auto

//others

ProgettoEntity:1:descrizione=Sono Elon Musk, e mi servono soldi per andare sulla luna
ProgettoEntity:1:nome=Viaggio-Luna
ProgettoEntity:1:budget=6000000
ProgettoEntity:1:azienda=Tesla
ProgettoEntity:1:Progress=100.0
ProgettoEntity:1:Stake=6000000


### Software Architecture-KeyValue

![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureKVMulti.png)


The software architecture, based on the JPA software architecture, fully shares the division into levels and the packages that make up each level. What distinguishes the two architectures is the additional package that makes up the layer
backend package, namely the lvDBConnect package, which manages the KeyValueDataBase.
The classes that make up this package are:

- **Connect** : opens the connection with the levelDBStore and provides the operations to interact with it
- **DepositoDatiLevelDb** : extension of the class DepositoDati present in the JPAConnect, in addition to being able to use its functionality, it offers additional functions that allow the higher level to obtain and write information on the cache



# Class Implementationù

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

- **isSetup():Boolean** - checks wheter the connection to one of the shards was succesfull or not
- **Connect()** - create the default connection with the read shard
- **close():void** - close the opened connection
- **changeConnection(String str):void** - close the opened connection,of there is one,and open the new one the the shard specified in the argument
- **clearEntity(String cache,String entityName):void** - delete from the specified connection all the key-value pairs that present as entityName the value passed as the second argument
- **writeEntity(String entityName, Vector attributes, Vector values): void** - writes into the specified shard a new key-value instance with the attributes and values given as arguments
- **deleteSingleEntity(String cache,String entityName,String primaryKey):void** - delete from the specified shard all the key-value rows related to the entity and key given as arguments
- **updateSingleValue(String cache,String entityName,String primaryKey,String attribute,String newValue):void** - update an attribute of entity of a shard,all specified in the arguments,with the new value
- **readSingleValue(String cache,String entityName,String primaryKey,String attribute):String** - return the value of the attribute of the entity in the specified shard
- **readEntity(String cache,String entityName,String primaryKey):List<Vector<String>>** - return a list of all the values belonging to the specified entity in a shard
- **readAllEntity(String cache,String entityName):List<Vector<String>>** - return all the values belonging to a certain type of entity in a shard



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
- **getEntityFromLevelDb(String EntityName, String entityID ):Vector<String>** - returns the list of instances present in the read shard with the value of Entity name and Primary Key equal to those specified as a function parameter
- **DepositoDatiLevelDb()** - class constructor, initializes the vectors agencyAtt, projectsAtt,messageAtt,finanziamentoAtt,deleteAtt with the names of the attributes of the various entities
- **getAgency(String agencyName):Vector<String>** - it returns cached information about the company whose name is specified as a function parameter
- **getAgency(String agencyName,String password):Vector<String>** - returns an empty vector in the case in which a company with the name and value of the password specified as argument of the function are not present in the cache, otherwise returns the information of the specified company
- **getAggiornamentoFatto(): return the boolean aggiornamentoFatto,used to indicate wheter or not the update of the mysql db is finished
- **setAggiornamentofatto(boolean aggiornamentoFatto):void** - set the value of boolean aggiornamentoFatto inside the class with the one specified in the argument
- **getRoutinesInExecution(): return the boolean routinesInExecution,used to indicate wheter or not the routines of update(meaning both from shards to db and viceversa) is still going
- **setRoutinesInExecution(boolean routinesInExecution):boolean** - return the value of the boolean routinesInExecution inside the class with the one specified in the argument
- **insertAgency(Vector<String> val):void** - it inserts the company in the mysql db,and the updating the read shard with all the agencies present in the db
- **getListAgency():List<String>** - returns the list of agencies in the read shard
- **getProjects(String agencyName):List<RowTableProjects>** - returns the list of projects (having as owner the company whose name is specified as a function parameter) that are present in the read shard 
- **getProjectsWithoutStake():List<RowTableProjects>** - returns the list of all projects in the read shard without their progress 
- **getProject(int idProgetto):List<Vector<String>>** - returns information about the project whose id is passed as an argument of the function that are present in the read shard
- **getProgress(int id_progetto):double** - returns the value of the progress relative to the project whose id is passed as the function's argument. To do this, the function uses the information in the database
- **getDescriptionProject(int id_project):String** - returns the description, present in the read shard,relative to the project whose id is passed as argument of the function
- **iAmOwner(int projectId,String agencyName):boolean** - returns true if the company, whose id is passed as function parameter, is the company owner of the project whose id is passed as function parameter, otherwise it returns false. The function uses the information present in the read shard
- **getSommaStakes(int selectedProjectID):int** - returns the sum of the funding received by the project whose id is passed as argument to the function. This information is taken from the read shard
- **getMessages(String agencyName):List<RowTableMessage>** - returns from the read shard the list of messages having as receiver the company whose name is passed as argument of the function 
- **getDescriptionMessage(int id_message):String** - returns the description present in the read shard relative to the message whose id is passed as argument of the function
- **deleteMessage(int messageId):void** - delete from the read and delete shard the message, if present, whose id is passed as argument of the function
- **insertProject(Vector<String>vector):void** - insert into the read and insert shard a new project with the values passed as arguments
- **insertMessage(Vector<String>vector):void** - insert into the read and insert shard a new message with the values passed as arguments
- **updateStake(int selectedStake,String agencyName,int selectedProjectid,boolean add):void** depending on the boolean add,the function will add/update with the newStake passed as argument the relative project and its funds,both in the read and update shard
- **deleteMyStake(int selectedProjectId,String agencyName):void** - the function reset the fund of a project(and consequently the progress) of a project in the read shard
- **deleteProject(int selectedProjectId):void** - delete the project from the read shard and add a now row in the delete shard,meaning the project that will be deleted when the routine is in execution
- **clearCache(String cacheName):void** - clear the specified shard
- **readProgettoFromMySql(String agencyName): void** - read all the projects from mysql db and add their relative informations in the read shard
- **readMessagioFromMySql(String agencyname): void** - read all the messages, whose receiver is the one specified in the argument, from mysql db and add their relative informations in the read shard
- **readAziendaFromMySql(): void** - read all the agencies from mysql db and add them in the read shard
- **getProjectsWrites(): List<Vector<String>>** - retrieve from the read shard all the projects. The distinction will be next made based on the value of the id
- **getMessagesWrites(): List<Vector<String>>** - retrieve from the insert shard all the messages that will be insert in the mysql db
- **copyProjectAndFundsInDB(List<vector<String>> projects,String agencyName):void** - insert into the mysql db the projects specified in the argument,with the respective funds taken from the update shard.A remapping of the id will be executed if needed.
- **copyMessagesInDB(List<Vector<String>> messages):void** - insert into the mysql db the messages given in the argument
- **deleteEntitiesInMySql(String agencyName):void** - retrive from the delete shard all the entities that must be deleted from the mysql db








