# Key-Value implementation

![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureKVMulti.png)

As explained in the feasibility study, in this project it is decided to entirely translate the relational model into a key-value one. The bucket of key-value data will be stored on the client-side and it is implemented by the use of 4 shard, constantly updated from a routine executed by the Gestore class.

The classes are implemented using the Java programming language and the key-value databases are implemented using the [leveldb library ported in the Java programming language.](https://github.com/dain/leveldb).

The handle of the shards-key-value-database is performed using the following **packages**.
* **lvDbConnect**: This package represent the back-end of the application and provides the system to connect himself to the leveldb databases and perform action on them.
* **applicationMiddle**: The _Gestore_ class in this package provides routines to handle the two-phase commit method introduced in the feasibility study. The _wrapperDbs_ class has been created to simply handle the switch between the connection with the shards and the main server.

First of all lets to explore **lvDbConnect package**, which is formed by two classes: _Connect_ and _DepositoDatiLevelDb_.

## lvDbConnect

### **Connect**

The Connect class has the purpose of hiding to the DepositoDatiLevelDb any information related
to the connection with the shards forming the horizontal partition of the data in the database, so
this class realizes the lower back-end level of the application.

The connection and the creation between and of one specific shard is performed simply "opening" the connection to a specific file with the _createIfMissing_ option setted up.

```
options.createIfMissing(true);
try {
    db =  factory.open( new File("key-value-database-name"), options);
    } catch (IOException e) {
     // handle exception, then
     db = null;
    }
```

The class provides a public function allowing, depending on the name specified in the argument,
to switch from one shard to another one, where it will be executed the action.

```
this.close();
    if(str.equals("read"))
        // connect to "read-shard"	   	    
    else if(str.equals("delete")) 
    	// connect to "delete-shard"
    else if(str.equals("insert"))
       // connect to "insert-shard"	
    else if(str.equals("update")) 
       // connect to "update-shard"
```
This function is part of the paradigm used for all the other functions defined in the class:
change the connection, execute the operation, close the connection.

The code below shows an example of this paradigm.
``` 
   this.changeConnection("action_to_perform");
   try{
      // perform operations

   } catch (Exception e ){
      // handle exception

   } finally {
     // close operations and connection

     this.close();     	
   }
```

When the _Connect's_ methods try to write on the key-value databases, they use the key-structure explained in the feasibility study, in order to do so the algorithm used is explained above:
``` 
WriteBatch batch = db.createWriteBatch();
String primaryKey = entityName + ":" + values.get(0);
try {
    for( int i = 1; i < attributes.size() ; i++){
        String key = primaryKey + ":" + attributes.get(i);
        batch.put( bytes(key), bytes(values.get(i)));
    }
    db.write(batch);
    } catch (Exception e ){
       // handle exception       
    } finally {
       // batch close
       // connection close
    }
```
It is used a batch to perform a write operation on the key-value database because it is important to maintains consistency from the entities stored in the key-value database with the ones stored in the MySQL server. If entity does not contains all the attributes that are necessary to store it in the relational model it is not possibile copy it in the main server, so it is better that the entity is not stored even in the key-value database ( operation failed ).

Note that every write's operations in the key-value model is performed in the same way, independently on which shard it is looking for. The key-structure of the key-value database is always the same in every database, but the delete-shard in the feasibility study was implemented using the structure:
```
EntityName:id
```
In this implementation even the delete shard maintains the same structure of the other shards in order to unify the write and search methods for every of them. So the structure used in for the delete-shard is
```
EntityName:id:oneAttribute = attributeValue
```
The routine that perform the two-phase commit will get the EntityName and the id of the object, that the user want to delete in the relational model, from the delete-shard and it will not consider the attribute name and value. 

**Private attributes:**

- **option:Option** = new Option() 
- **db:Db**=null 

**Public Methods**

- **isSetup()**:Boolean - checks wheter the connection to one of the shards was succesfull or not 
- **Connect()**:void create the default connection with the read shard 
- **close()**:void  close the opened connection 
- **changeConnection(String str)**:void - close the opened connection,of there is one,and open the new one the the shard specified in the argument 
- **clearEntity(String cache,String entityName)**:void - delete from the specified connection all the key-value pairs that present as entityName the value passed as the second argument 
- **writeEntity(String entityName, Vector attributes, Vector values)**: void  writes into the specified shard a new key-value instance with the attributes and values given as arguments 
- **deleteSingleEntity(String cache,String entityName,String primaryKey)**: delete from the specified shard all the key-value rows related to the entity and key given as arguments 
- **updateSingleValue(String cache,String entityName,String primaryKey,String attribute,String newValue)**:update an attribute of entity of a shard,all specified in the arguments,with the new value 
- **readSingleValue(String cache,String entityName,String primaryKey,String attribute)**:String- return the value of the attribute of the entity in the specified shard 
- **readEntity(String cache,String entityName,String primaryKey)**:List<Vector<String>> - return a list of all the values belonging to the specified entity in a shard 
- **readAllEntity(String cache,String entityName)**:List<Vector<String>> return all the values belonging to a certain type of entity in a shard. 

### DepositoDatiLevelDb
DepositoDatiLevelDb extends the DepositoDati class of the jpaConnect package. Using this method the class is able to communicate with both MySQL-Server and key-value shards using respectively the _Connect_ classes in the jpaConnect and levelDbConnect package. This is made to allow the routines that perform the two-phase commit to handle both connection using unique object.

DepositoDatiLevelDb provides a set of application-dependent methods to interact with one of the shard.The classic method consists on ordering the values passed as arguments in the same way of their relative attributes, execute one of the functions provided by the Connect class and then, if needed, return the results in a way that can be interpretable by the class that called the function.

Every time a new DepositoDatiLevelDb object is constructed, there are created vectors that contains strings of all the attribute's names of the entities stored in the key-value databases.

When it is called DepositoDatiLevelDb's method, first of all, it is necessary to acquire the lock on the object, because there are two entities ( user and background-routine ) that share the same connection to the key-value databases, so the system needs to be sure that this operations are performed in mutual exclusion.
```
AtomicBoolean lock = new AtomicBoolean(false);

// getLock code
    synchronized(lock) {
    	if(lock.get()==true)
            try {
    		lock.wait();
    	    }catch(Exception e){
            // handle exception
            
            }else
    	        lock.set(true);
    
// freeLock code
    synchronized(lock){
        lock.set(false);
        lock.notifyAll();
    }
``` 

If it is called a DepositoDatiLevelDb's method which want to access to the "read" shard, to retrieving datas that must to be shown to the user, the paradigma used consist on call a _Connect_ function in order to get datas, control if datas are corrupted or empty and sequentialises them in order to prepare them to the user interface. 

If it is called a DepositoDatiLevelDb's method which want to access to the "write" shards then multiple operations must be performed in order to maintains a good level of consistency:
1. The system needs to be sure that the primaryKey of the relational model would be preserved to be unique.
2. The system needs to write the data in the specific write-shard.
3. Than the system needs to control if this insertion would change the read-shard.
4. If it does, the system must access to the read-shard to maintain the consistency of the shards.

In order to solve the point 1 problem, it is assumed that there are no rows with Id higher than 1000000 ( that is because it is assumed that in the relational database the are less than 1000000 rows for each entity, if this value will reach, the application will have to be simply updated changing this number ), so when the user want to insert new entity in insert-shard the entity will takes an Id higher than 1000000. After that, the system updates the other shards with the new entity. Doing such a thing, it is possibile to distinguish in the other shards which rows have been inserted from the user but are not copied yet in the relation database.  

 
    
**Private attributes**

- **conn:Connection**=null
- **agencyAtt:Vector<String>**=new Vector<String>() 
- **projectsAtt:Vector<String>**=new Vector<String>() 
- **messageAtt:Vector<String>**=new Vector<String>() 
- **finanziamentoAtt:Vector<String>**=new Vector<String>() 
- **deleteAtt:Vector<String>**=new Vector<String>() 
- **aggiornamentoFatto:boolean**:boolean=false  
- **routinesInExecution:boolean**=false 


**Public methods**

- **createConnection()**:Boolean - it checks whether the connection to the database was successful or not
- **getEntityFromLevelDb(String EntityName, String entityID )**:Vector<String> - returns the list of instances present in the read shard with the value of Entity name and Primary Key equal to those specified as a function parameter
- **DepositoDatiLevelDb()** - class constructor, initializes the vectors agencyAtt, projectsAtt,messageAtt,finanziamentoAtt,deleteAtt with the names of the attributes of the various entities
- **getAgency(String agencyName)**:Vector<String>** - it returns cached information about the company whose name is specified as a function parameter
- **getAgency(String agencyName,String password)**:Vector<String>** - returns an empty vector in the case in which a company with the name and value of the password specified as argument of the function are not present in the cache, otherwise returns the information of the specified company
- **getAggiornamentoFatto()**:boolean: return the boolean aggiornamentoFatto,used to indicate wheter or not the update of the mysql db is finished
- **setAggiornamentofatto(boolean aggiornamentoFatto)**:void: set the value of boolean aggiornamentoFatto inside the class with the one specified in the argument
- **getRoutinesInExecution()**:boolean: return the boolean routinesInExecution,used to indicate wheter or not the routines of update(meaning both from shards to db and viceversa) is still going
- **setRoutinesInExecution(boolean routinesInExecution)**:void: return the value of the boolean routinesInExecution inside the class with the one specified in the argument
- **insertAgency(Vector<String> val)**:void - it inserts the company in the mysql db,and the updating the read shard with all the agencies present in the db
- **getListAgency()**:List<String> - returns the list of agencies in the read shard
- **getProjects(String agencyName)**:List<RowTableProjects> - returns the list of projects (having as owner the company whose name is specified as a function parameter) that are present in the read shard 
- **getProjectsWithoutStake()**:List<RowTableProjects> - returns the list of all projects in the read shard without their progress 
- **getProject(int idProgetto)**:List<Vector<String>> - returns information about the project whose id is passed as an argument of the function that are present in the read shard
- **getProgress(int id_progetto)**:double - returns the value of the progress relative to the project whose id is passed as the function's argument. To do this, the function uses the information in the database
- **getDescriptionProject(int id_project)**:String - returns the description, present in the read shard,relative to the project whose id is passed as argument of the function
- **iAmOwner(int projectId,String agencyName)**:boolean - returns true if the company, whose id is passed as function parameter, is the company owner of the project whose id is passed as function parameter, otherwise it returns false. The function uses the information present in the read shard
- **getSommaStakes(int selectedProjectID)**:int - returns the sum of the funding received by the project whose id is passed as argument to the function. This information is taken from the read shard
- **getMessages(String agencyName)**:List<RowTableMessage> - returns from the read shard the list of messages having as receiver the company whose name is passed as argument of the function 
- **getDescriptionMessage(int id_message)**:String - returns the description present in the read shard relative to the message whose id is passed as argument of the function
- **deleteMessage(int messageId)**:void- delete from the read and delete shard the message, if present, whose id is passed as argument of the function
- **insertProject(Vector<String>vector)**:void- insert into the read and insert shard a new project with the values passed as arguments
- **insertMessage(Vector<String>vector)**:void - insert into the read and insert shard a new message with the values passed as arguments
- **updateStake(int selectedStake,String agencyName,int selectedProjectid,boolean add)**:void - depending on the boolean add,the function will add/update with the newStake passed as argument the relative project and its funds,both in the read and update shard
- **deleteMyStake(int selectedProjectId,String agencyName)**:void - the function reset the fund of a project(and consequently the progress) of a project in the read shard
- **deleteProject(int selectedProjectId)**:void - delete the project from the read shard and add a now row in the delete shard,meaning the project that will be deleted when the routine is in execution
- **clearCache(String cacheName)**:void - clear the specified shard
- **readProgettoFromMySql(String agencyName)**: void - read all the projects from mysql db and add their relative informations in the read shard
- **readMessagioFromMySql(String agencyname)**: void - read all the messages, whose receiver is the one specified in the argument, from mysql db and add their relative informations in the read shard
- **readAziendaFromMySql()**: void - read all the agencies from mysql db and add them in the read shard
- **getProjectsWrites()**: List<Vector<String>> - retrieve from the read shard all the projects. The distinction will be next made based on the value of the id
- **getMessagesWrites(): List<Vector<String>> - retrieve from the insert shard all the messages that will be insert in the mysql db
- **copyProjectAndFundsInDB(List<vector<String>> projects,String agencyName)**:void - insert into the mysql db the projects specified in the argument,with the respective funds taken from the update shard.A remapping of the id will be executed if needed.
- **copyMessagesInDB(List<Vector<String>> messages)**:void - insert into the mysql db the messages given in the argument
- **deleteEntitiesInMySql(String agencyName)**:void - retrive from the delete shard all the entities that must be deleted from the mysql db


### Gestore

The class Gestore has the purpose of creating a "scheduler" that will execute the routine of data exchange from shards to database and viceversa, then the routine has to update the messages table, projects table and agencies box, every 30 seconds

Private attributes:

- **d : DepositoDatiLevelDb** 
- **tm : TableMessage**
- **tp : TableProjects**
- **cb : ChoiceBox**
- **agencyName : String**
- **timer : Timer = null**
- **task : TimerTask = null**
- **Mysql_active:Boolean**
- **KV_active:Boolean**


**Public methods**

- **Gestore(DepositoDatiLevelDb d,TableProjects tp,TableMessage tm,ChoiceBox cb,String agencyName)** - class constructor, initializes the class attributes with the variables passed as the argument

- **setStatusMySql(Boolean value):void** - it initializes the Mysql_active variable with the value passed as the argument of the function

- **setStatusKV(Boolean value):void** - it initializes the KV_active variable with the value passed as the argument of the function

- **startAggiornamento():void** - create, using the constructs Timer and TimerTask, a "scheduler" that will call every 15 seconds the function aggiorna()

```
timer = new Timer();
task = new TimerTask() 
{
	public void run() 
	{
					
		aggiorna();
					
	}
};
timer.schedule(task, 0, 15000);

```

- **fromCacheToDB():void** - it copies projects, fundings and messages from the shards to the database and clears the shards

```
		List<Vector<String>> projects = d.getProjectsWrites();
		//Copio i progetti e i finanziamenti nel database
		d.copyProjectAndFundsInDB(projects,agencyName);
		List<Vector<String>> messages = d.getMessagesWrites();	
		//Copio i messaggi nel database e aggiorno l'id nella cache
		d.copyMessagesInDB(messages);
		d.deleteEntitiesInMysql();
		d.clearCache("insert");
		d.clearCache("update");
		d.clearCache("delete");
```

- **endAggiornamento():void** -stops the "scheduler" previously created

```

{
	timer.cancel();
	timer.purge();
}

```

**Private methods**

- **aggiorna():void** -retrieves from the database/read shard the projects and messages related to the agency that previously logged in, and also all the agencies, and updates all the specific constructs

```

{
	        tp.updateProjects(d.getProjects(agencyName));
		List<RowTableMessage> messaggiDaAggiungere = d.getMessages(agencyName);
		tm.updateMessages(messaggiDaAggiungere);
		if(cb.getValue()==null||cb.getValue().toString().equals("")) 
			cb.setItems(FXCollections.observableArrayList(d.getListAgency()));
}

```

### wrapperDbs
This is an abstract interface class which has been create to simply handle the simulation of the online-offline switch of the clusters and the MySQL-Server.

Using this class the system can switch connection to databases simply assign an object of DepositoDati ( jpaConnect package ), if it want to connect only to the MySQL-Server, or an object of DepositoDatiLevelDb, to an instance of wrapperDbs in Fundracing class.
```
// creation of the object at the beginning ( it is assumed key-value online )
private DepositoDati dbMySql = new DepositoDati();
private DepositoDati dbKV=new DepositoDatiLevelDb();

private wrapperDbs deposito=dbKV;

// when want to switch
deposito = dbMySql;
```
**Public Methods**
- public abstract List<RowTableProjects> getProjectsWithoutStake();
- public abstract Vector<String> getAgency(String agencyName,String password);
- public abstract void getLock();
- public abstract void freeLock();
- public abstract void setAggiornamentoFatto(boolean b);
- public abstract boolean getAggiornamentoFatto();
- public abstract void deleteMessage(int i);
- public abstract List<RowTableMessage> getMessages(String agencyName);
- public abstract void updateStake(int selectedStake, String agencyName, int selectedProjectId, boolean add) ;
- public abstract List<RowTableProjects> getProjects(String agencyName);
- public abstract void insertProject(Vector<String>vector);
- public abstract boolean iAmOwner(int selectedProjectId, String agencyName);
- public abstract List<String> getListAgency();
- public abstract void deleteMyStake(int selectedProjectId, String agencyName);
- public abstract void deleteProject(int selectedProjectId);
- public abstract Boolean isMyStake(String agencyName, int selectedProjectId) ;
- public abstract int getSommaStakes(int selectedProjectID);
- public abstract List<Vector<String>> getProject(int idProgetto);
- public abstract void insertMessage(Vector<String>vector);
- public abstract void close();
- public abstract String getDescriptionProject(int selectedProjectID);
- public abstract String getDescriptionMessage(int selectedMessageID);
- public  abstract Vector<String> getAgency(String agencyName);
- public abstract void insertAgency(Vector<String> val);
- public abstract void clearCache(String name);
- public abstract void deleteEntitiesInMysql();
- public abstract void copyMessagesInDB(List<Vector<String>>a);
- public abstract List<Vector<String>> getMessagesWrites();
- public abstract  List<Vector<String>> getProjectsWrites();
- public abstract void copyProjectAndFundsInDB(List<Vector<String>> projects,String agencyName);
- public abstract  void readProgettoFromMySql(String agencyName);
- public abstract void readMessaggioFromMySql(String agencyName);
- public abstract void readAziendaFromMySql();

