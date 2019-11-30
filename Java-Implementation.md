
![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureMySQLMulti.png)

The application has been designed as a multi-client application. Each company leader has the possibility to launch its own application, which will connect independently with the server side, or the database.
The program can be divided into 3 macro-components: front-end, middleware and back-end.

The front-end is the part of the program visible to the user and with which he can interact. This level is made up of all classes belonging to the applicationFront package:
- **Fundracing** : the main class, in which all objects that will be displayed are instantiated
- **TableMessage** : the class that configures the message table
- **TableProject** : the class that configures the project table
- **RegistrationForm** : the class that manages the frame that opens when you click the button to register

The middle layer, or middleware, is, as the name itself suggests, an intermediate layer between the front-end and the back-end; it is represented by the applicationMiddle package and provides utilities at the top level while exploiting functionalities pertaining to the lower one. 
The middle layer is made up of the following classes:

- **RowTableMessage** : Java construct needed to build the message table
- **RowTableProject** : Java construct necessary for the construction of the table of projects
- **Interface** : component that positions the elements within the graphical interface visible to the user.
- **Gestore** : component that has the task of periodically updating the two tables (Projects Table and Message Table) and the drop-down menu containing all the agencies enrolled in the network.


The back-end is the "lower" level, which has the ability to create a connection with the database and use it to interact with the database itself through the execution of queries.
The back-end classes, belonging to the mysqlConnect package, are:

- **Connect** : creates the connection and performs the operations with the database. 
- **DepositoDati** : exploits the Connect class functionality in order to offer functions that can be called from higher levels, so that they can relate to the database.


### ApplicationFront Package

The classes have been implemented using the Java programming language.
The software mechanism developed presents the user with an interactive interface through which he can "work" within the network of companies.
The Front End is composed of 3 classes:

**1)Fundracing**

It is the main class of the application, as it instantiates all the entities necessary for the correct functioning of the interface and inserts them into the scene.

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

This class builds up the table of the application that will show all the projects entered by the enrolled companies in the network.
It is a typical Java construct that has both a constructor in which all columns are initialized and a function that allows the user to update the content visible within the table itself.


Private attributes:
- **projectsList:ObservableList<RowTableProjects>** - this attribute represents a list containing all the rows in the table.

Public Methods:
- **TableProjects()** - this class constructor inizializes the table columns and then adds them to the table
- **updateProjects(List<RowTableProjects> projects):void** - this function clears all the content of the table and replaces it with the informations stored in the List passed as argument.

**3)TableMessage**

Specular of TableProject, but for messages, it is the table of the application that will show all the requests for financing received from the agency that has logged in.
It also has a constructor in which all the columns are initialized and a function that updates the contents of the table itself.

Private attributes:

- **messagesList: ObservableList\<RowTableMessage>** - this attribute represents a list containing all the rows in the table. 

Public methods:

- **TableMessage()** - class constructor, inizializes the table columns and then adds them to the table.
- **updateMessages(List\<RowTableMessage> messages):void** - this function clears all the content of the table and replaces it with the informations stored in the List, passed as argument.



**4) RegistrationForm**

The main purpose of the RegistrationForm class is to provide the user with a mechanism for registering in the network of companies. During registration, the user is required to provide all the information regarding the to-be-enrolled company, such as business name, location and so on.
Checks are performed on all the provided data before they are actually inserted. The enforced constraints are:


- The agency musn't already be enrolled with the same business name in the network.
- The content of the fields _password_ and _confirm module password_ must be the same (inside the registration form the possibility to enter the password without making the individual characters visible is provided).
- The ZIP code field must have only numerical values.
- All fields must be filled before submitting the form.

The _submit_ button is associated with the mechanism to check whether the information provided in the registration form is correct against the aforementioned constraints. Depending on the violation detected, different warning messages appear.
The _discard_ button closes the window.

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
The middle layer includes all those classes that provide support for front-end classes, but with whom the user do not interact directly.
These classes are the ones which interact directly with the back-end level. They are:


**1) RowTableProject**

This is a typical Java construct imitating the structure of the columns of the table of projects. The private fields represent the content of the various columns of the TableProgects table. In addition to the constructor, in which these private fields are initialized, _getter_ methods necessary for filling the table are also provided.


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

This class has the same purpose of RowTableProject, but works with messages rather than projects. As in the previous case, this class has a constructor in which all the private fields are initialized, and the _getter_ methods used to fill the table. Each private field corresponds to a column of the TableMessage table.


Public attributes:

- **id:SimpleIntegerProperty**
- **id_project:SimpleIntegerProperty**
- **data:SimpleStringProperty**
- **mittente:SimpleStringProperty**
- **destinatario:SimpleStringProperty**
- **messaggio:SimpleStringProperty**
- **stake:SimpleIntegerProperty**

Each attribute of the class corresponds a column in the table.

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

The Interface class handles the entire graphic component of the interface. It presents two constructors, one that takes in input all the fields created in the class Fundracing and positions them inside the scene, setting also possible dimensions and specific characteristics, and one which handles the setting up and positioning of the graphic components of RegistrationForm.


Public Methods:
- **Interface(Button login, TextField tf_companyName, Label table_title, TableProjects table, 
			TextArea description, TextField name_project, TextField total_budget, Button insert, Button delete,
			ImageView iv1, TextField stake, Button update, Label name_agency, Label address_agency, Label site_agency,PasswordField tf_password,
			Label l_agencyName,Label l_password, TableMessage table_message, Label l_stake, Label l_description, Label l_total_budget,
			Label l_project_name, Label messages_received, Button accept, Button refuse, Label l_description_message, TextArea description_message,
			TextField stake_message, TextField project_message, Label l_stake_message, Label l_project_message, Button send,
			ChoiceBox choice_agency, Label message_receiver)**

- **Interface(RegistrationForm form)**

**4)wrapperDbs**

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

### MysqlConnect Package

The classes are implemented using the Java programming language.


![archetture diagram](https://github.com/guidogagl/LSMDB/blob/master/img/backend_diagram.png)


The two classes of the mysqlConnect package are Connect and DepositoDati.


**1)Connect**

The Connect class has the purpose to shield from the DepositoDati class any information related to the database, thus realizing the entire back-end level of the application. This is the reason why it is only aware of the existence of the database and it is completely shielded from everything else. 

The class provides two public overloaded methods for querying the database. The first makes classic queries through the Statement class, while the second prepares queries to make multiple calls efficient through the Prepared Statement class.
The classic way to perform a query in the Connect class is to create the statement, execute the query, fetch the result and finally close the statement.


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
Before closing the 'stmt', the fetch of the result is inserted in a list of string vectors, in order not to lose the ResultSets.
The only alternative to fetching results would be to mix middle-layers and back-ends by creating _smtm_s at the DepositoDati level. In order to avoid this, we opted for the following implementation.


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


When a call with a PreparedStatement statement is made, Connection class recognizes the type of variable to be set through the directive StringUtils.isStriclyNumeric(). This is the reason why, throughout the application, checks must be carried out on the actual type of the inserted data. In fact, if the user were to enter a numerical value in a field requiring a string one, this value would be incorrectly identified by Connection class, resulting in errors in the database.


Public Attributes:

- **username : String = root** 
- **password : String = root**
- **SSL : String =  &requireSSL=true**
- **connStr: String**
- **conn : Connection = null**


Private Methods:

- **fetchRows(Result, int) : List<Vector<String>>** - it takes as an argument the result set of a query along with the number of columns in the result table and fetches the result on a list, which is then returned by the function.


Public Methods:

- **Connect()** - constructor, creates a Connection-type connection with the database and assigns it to the private attribute conn
- **close()** - it closes the connection instantiated by the private attribute conn
- **query(String, int): List<Vector<String>>** - it executes a query passed by argument and returns the result set in a list. The number of columns in the result table is passed as argument
- **query(String, int, Vector<String>): List<Vector<String>>** - method in overload with the previous one that executes a query through a preparedStatement. The data to assign to the prepared statement are passed as argument.


**2)DepositoDati**

DepositoDati provides a set of application-dependent methods to query the database and to return to the front-end the required information.
The classic method by which DepositoDati interrogates the database consists of writing the query desired by the user, building an instance of Connect, calling a method of Connect and then closing the connection:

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

### Java Diagrams

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/javaImplementation1.png)
*Fig. 1: The picture represents the applicationFront package*

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/javaImplementation2.png)
*Fig. 2: The picture represents the applicationMiddle package*

(cliccare questo link se si è interessati a vedere quest'ultima immagine ingrandita)
https://github.com/guidogagl/LSMDB/blob/master/img/javaImplementation2.png
