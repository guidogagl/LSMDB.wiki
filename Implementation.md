# Software Architecture

### Software Architecture-JDBC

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


### Software Architecture-JPA

![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureJPAMulti.png)

The software architecture-jpa shares with the software architecture-mysql both the fact of being multi-client and the three-level structure (front-end, middleware and back-end) whose two out of three are identical (front end and middleware). What distinguishes them is the back-end level.
In this case, in fact, the back-end, although having the same task, is made up of the following packages:

- **JpAEntities** : is a software abstraction of the tables that make up the database, and as such each table involved is mapped onto a class
- **JPAConnect** : uses the structure provided by the JPAEntities package to interact with the database

# Class Implementation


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



### jpaConnect package

The JPA Connect package consists of three classes: DepositoDati, FundracingEntityManager and FundracingManager.
Together with the jpaEntities package, forms the back-end of our application.


**1)FundracingEntityManager**

Within this class an object of type EntityManager is created. This instance allows the insert and the removal of instances of persistent entities, as well as to find entities using their primary key and to query the various entities.
We have also implemented functions that allow to perform the various operations CRUD; the classes Template are used both as a return value of the function as well as the type of arguments that are passed to the function itself.
In this way it is possible to define generic CRUDs, which can be used for any entity, without the need to create a specific function for each entity. An example of a CRUD operation is shown in the following portion of code (Create operation)


```
    public <T> T create( T entity ){
        if( entity == null )
            return null;
        if(!em.isOpen())
        	em=emf.createEntityManager();
        try {
            em.getTransaction().begin();
            em.persist(entity);
            em.getTransaction().commit();    
        } catch(Exception ex){
            ex.printStackTrace();
            return null;
        }finally {
        	em.close();
        	return entity;
        }
    }
```

In this example, the function argument represents the Entity we want to save in our database. 
Also in the case of the update function the argument that is passed is the Entity on which we want to make changes.

In the case of the read and delete operations, in addition to the id of the Entity to be read or deleted, we must also pass as argument of the function the type of the class related to the Entity on which we want to perform the operation. This is in fact required by the find() function, which returns a object belonging to the same class as the one specified as first argument and having as id the value specified as second argument, and by the function getReference(), used during the delete operation.


```
    public <T> T read(Class<T> tableClass, String id) {
       if(!em.isOpen())
    	   em=emf.createEntityManager();

        T result = null;

        try {
            em.getTransaction().begin();
            result  =  em.find(tableClass, id);
        } catch (Exception ex) {
            ex.printStackTrace();
        } finally {
            em.getTransaction().commit();
            em.close();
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



**2) FundracingManager**

Within this class the specific CRUD are created for each entity of our application (using the functions of the class FundracingEntityManager), such as the operation Create on the CompanyEntity below:


```
    public AziendaEntity createAgency(String nomeAzienda,
                        String urlLogo,
                        String urlSito,
                        String indirizzo,
                        Integer cap,
                        String password )
    {

        AziendaEntity newAzienda = new AziendaEntity();
        newAzienda.setNomeAzienda(nomeAzienda);
        newAzienda.setUrlLogo(urlLogo);
        newAzienda.setUrlSito(urlSito);
        newAzienda.setIndirizzo(indirizzo);
        newAzienda.setCap(cap);
        newAzienda.setPassword(password);

       if(fem == null){
            System.out.print("Impossibile costruire connessione con il database");
            return null;
        }

        AziendaEntity ret = fem.create(newAzienda);

        if (ret == null)
            System.out.print("Elemento non trovato nel database");

        return ret;
    }
```


It also handles any errors that may occur during the execution of the functions implemented in the class FundracingEntityManager, following the schema below.


```
create an instance of FundracingEntityManager and assign it to the 'fem' variable
if creation not successful (isSetup returns false)
	return null
operate the fem function
close the connectionr
return the result
```


**3) DepositoDati**

DepositoDati provides a set of application-dependent methods for querying the database and returning the information it needs to the front-end. To do this, it uses an instance of the FundracingManager class. The pattern followed is as follows


```
create a FundracingManager object
if creation not successful(isSetup returns false)
	return null
execute the query or the CRUD operation
close the connection
return the result
```

### jpaEntities package

The JPA Entities package consists of four classes: AziendaEntity, FinanziamentoEntity, MessaggioEntity, ProgettoEntity. Each Entity represents a table that is saved in the database and each instance of an Entity represents a row of that table.


**1)AziendaEntity**

It represents the implementation of the 'azienda' table in the database.

```
@Entity
@Table(name = "azienda", schema = "esercizio1", catalog = "")
public class AziendaEntity {
    private String nomeAzienda;
    private String urlLogo;
    private String urlSito;
    private String indirizzo;
    private Integer cap;
    private String password;

    @Id
    @Column(name = "nomeAzienda", nullable = false, length = 500)
    public String getNomeAzienda() {
        return nomeAzienda;
    }
    public void setNomeAzienda(String nomeAzienda) {
        this.nomeAzienda = nomeAzienda;
    }

    @Basic
    @Column(name = "urlLogo", nullable = true, length = 500)
    public String getUrlLogo() {
        return urlLogo;
    }
    public void setUrlLogo(String urlLogo) {
        this.urlLogo = urlLogo;
    }

    @Basic
    @Column(name = "urlSito", nullable = true, length = 500)
    public String getUrlSito() {
        return urlSito;
    }
    public void setUrlSito(String urlSito) {
        this.urlSito = urlSito;
    }

    @Basic
    @Column(name = "indirizzo", nullable = true, length = 500)
    public String getIndirizzo() {
        return indirizzo;
    }
    public void setIndirizzo(String indirizzo) {
        this.indirizzo = indirizzo;
    }

    @Basic
    @Column(name = "cap", nullable = true)
    public Integer getCap() {
        return cap;
    }
    public void setCap(Integer cap) {
        this.cap = cap;
    }

    @Basic
    @Column(name = "password", nullable = true, length = 50)
    public String getPassword() {
        return password;
    }
    public void setPassword(String password) {
        this.password = password;
    }

}

```

**2) FinanziamentoEntity**

It represents the implementation of the 'finanziamento' table in the database. It contains an external key related to the company that carried out the financing and an external key related to the project financed.


```
@Entity
@Table(name = "finanziamento", schema = "esercizio1", catalog = "")
public class FinanziamentoEntity {
    private int id;
    private Integer budget;

    private AziendaEntity azienda;
    private ProgettoEntity progetto;


    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "azienda_id", nullable = false)
    public AziendaEntity getAzienda(){ return this.azienda ;};
    public void setAzienda(AziendaEntity _azienda){ this.azienda = _azienda; };

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "progetto_id", nullable = false)
    public ProgettoEntity getProgetto(){ return this.progetto ;};
    public void setProgetto(ProgettoEntity _progetto){ this.progetto = _progetto; };

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    public int getId() {
        return id;
    }
    public void setId(int id) {
        this.id = id;
    }

    @Basic
    @Column(name = "budget", nullable = true)
    public Integer getBudget() {
        return budget;
    }
    public void setBudget(Integer budget) {
        this.budget = budget;
    }

}

```


**3) MessaggioEntity**

It represents the implementation of the 'messaggio' table in the database. It contains an external key related to the sending company, an external key related to the receiving company and an external key related to the project for which financing is requested through the message.


```
@Entity
@Table(name = "messaggio", schema = "esercizio1", catalog = "")
public class MessaggioEntity {
    private int id;
    private String testo;
    private int stake;
    private Date data;

    private AziendaEntity destinatario;
    private AziendaEntity mittente;
    private ProgettoEntity progetto;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "destinatario_id", nullable = false)
    public AziendaEntity getDestinatario(){ return this.destinatario ;};
    public void setDestinatario(AziendaEntity _destinatario){ this.destinatario = _destinatario; };

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "mittente_id", nullable = false)
    public AziendaEntity getMittente(){ return this.mittente ;};
    public void setMittente(AziendaEntity _mittente){ this.mittente = _mittente; };

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "progetto_id", nullable = false)
    public ProgettoEntity getProgetto(){ return this.progetto ;};
    public void setProgetto(ProgettoEntity _progetto){ this.progetto = _progetto; };

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    public int getId() {
        return id;
    }
    public void setId(int id) {
        this.id = id;
    }

    @Basic
    @Column(name = "testo", nullable = false, length = 500)
    public String getTesto() {
        return testo;
    }
    public void setTesto(String testo) {
        this.testo = testo;
    }

    @Basic
    @Column(name = "stake", nullable = false)
    public int getStake() {
        return stake;
    }
    public void setStake(int stake) {
        this.stake = stake;
    }

    @Basic
    @Column(name = "data", nullable = false)
    public Date getData() {
        return data;
    }
    public void setData(Date data) {
        this.data = data;
    }
}

```


**4) ProgettoEntity**

It represents the implementation of the 'progetto' table in the database. It contains a foreign key related to the agency which created the project.


```
@Entity
@Table(name = "progetto", schema = "esercizio1", catalog = "")
public class ProgettoEntity {
    private int id;
    private String nome;
    private String descrizione;
    private Integer budget;
    private AziendaEntity azienda;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "azienda_id", nullable = false)
    public AziendaEntity getAzienda(){ return this.azienda ;};
    public void setAzienda(AziendaEntity _azienda){ this.azienda = _azienda; };
    

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    public int getId() {
        return id;
    }
    public void setId(int id) {
        this.id = id;
    }

    @Basic
    @Column(name = "nome", nullable = true, length = 500)
    public String getNome() {
        return nome;
    }
    public void setNome(String nome) {
        this.nome = nome;
    }

    @Basic
    @Column(name = "budget", nullable = true)
    public Integer getBudget() {
        return budget;
    }
    public void setBudget(Integer budget) {
        this.budget = budget;
    }

    @Basic
    @Column(name = "descrizione", nullable = true, length = 500)
    public String getDescrizione() {
        return descrizione;
    }
    public void setDescrizione(String descrizione) {
        this.descrizione = descrizione;
    }
}
```





