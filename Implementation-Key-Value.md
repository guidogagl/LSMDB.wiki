**Key-Value implementation**

![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureKVMulti.png)

As explained in the feasibility study, we have decided to entirely translate our relational model into a key-value on  with the exception
of the relations existing between the tables. Initially the translation has lead us to a single file 'levelDbStore' containing all the key-value backet
but later that single file has been splitted into 4 different shard, each one of them assigned to a specific operation(read,insert,update,delete).



The classes are implemented using the Java programming language

The two classes of the lvDbConnect are Connect and DepositoDatiLevelDb

1) **Connect**

The Connect class has the purpose of hiding to the DepositoDatiLevelDb any information related
to the connection with the shards the horizontal partition of the data in the database,so
this class realizes the lower back-end level of the application.
The class provides a public function allowing,depending on the name specified in the argument,
to switch from one shard to another one,where it will be executed the action.

```

this.close();
    	if(str.equals("read")){
    		 options.createIfMissing(true);
    	        try {
    	            db =  factory.open( new File("levelDbStore"), options);
    	        } catch (IOException e) {
    	            e.printStackTrace();
    	            db = null;
    	        }
    	}
    	else if(str.equals("delete")) 
    	{
    		options.createIfMissing(true);
	        try 
	        {
	            db =  factory.open( new File("levelDbDeleteStore"), options);
	        } catch (IOException e) 
	        {
	            e.printStackTrace();
	            db = null;
	        }
    	}
    	else if(str.equals("insert"))
    	{
    		options.createIfMissing(true);
	        try {
	            db =  factory.open( new File("levelDbInsertStore"), options);
	        } catch (IOException e) {
	            e.printStackTrace();
	            db = null;
	        }
    	}
    	else if(str.equals("update")) 
    	{
    		options.createIfMissing(true);
	        try {
	            db =  factory.open( new File("levelDbUpdateStore"), options);
	        } catch (IOException e) {
	            e.printStackTrace();
	            db = null;
	        }
    	}

```

This function is part of the paradigm used for all the other functions defined in the class:
change the connection,execute the operation,close the connection.

example

```

this.changeConnection(cache);
    	
        WriteBatch batch = db.createWriteBatch();
        String primaryKey = entityName + ":" + values.get(0);

        try {
            for( int i = 1; i < attributes.size() ; i++){
                String key = primaryKey + ":" + attributes.get(i);
                batch.put( bytes(key), bytes(values.get(i)));
            }
            db.write(batch);
        } catch (Exception e ){
            e.printStackTrace();
        } finally {
        	try {
        		batch.close();
        		this.close();
        	}catch(IOException e) {
        		e.printStackTrace();
        	}
        }


```

Private attributes

- **option:Option** = new Option() 
- **db:Db**=null 

Public Methods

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
- **readAllEntity(String cache,String entityName)**:List<Vector<String>> return all the values belonging to a certain type of entity in a shard 



2)**DepositoDatiLevelDb**


DepositoDatiLevelDb provides a set of application-dependent methods to interact with one of the shard.The classic method consists on
ordering the values passed as arguments in the same way of their relative attributes,execute one of the functions provided by the Connect class
and then,if needed,return the results in a way that can be interpretable by the class that called the function

**Private attributes**

- **conn:Connection**=null
- **agencyAtt:Vector<String>**=new Vector<String>() 
- **projectsAtt:Vector<String>**=new Vector<String>() 
- **messageAtt:Vector<String>**=new Vector<String>() 
- **finanziamentoAtt:Vector<String>**=new Vector<String>() 
- **deleteAtt:Vector<String>**=new Vector<String>() 
- **aggiornamentoFatto:boolean**:boolean=false  
- **routinesInExecution:boolean**=false 


Public methods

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


**4) Gestore**

The class Gestore has the purpose of creating a "scheduler" that will execute the routine of data exchange from shards to database and viceversa,and then update the messages table,projects table and agencies box, every 30 seconds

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


Public methods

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

Private methods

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

