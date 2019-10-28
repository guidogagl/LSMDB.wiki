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


### Requirements(i)

The system has to performs, every 5 seconds, the following operations:

**(i)** Real-time fetching of the projects insered in the network by all the agencies and consequential update of the personal project table

**(ii)** Real-time fetching of the requests received by the agency that logged in and their insertion in the message table

**(iii)** Real-time fetching of new agency subscribed in the network 


### Requirements(ii)

The system has to allow the users to carry out basic functions such as:

**(i)** to login

**(ii)** to read or insert projects, request messages or companies

**(iii)** to accept or refuse request messages

**(iiii)** to update,delete a stake or delete a project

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


![archetture diagram](https://github.com/guidogagl/LSMDB/blob/master/img/usecase.png)


The main actor of the application is an agency chief. The application provides to the user six different main functionalities:

**1)Login** The user can, by inserting the username and password, confirm its identity and access to private informations

**2)Registration** By filling in a predeterminated form, the user can register its agency inside the network and from now on have an active part in financing other projects and receive founds for its own

**3)View Agencies** The user can read all the agencies present in the network

**4)View Projects List** The chief agency will see,in a table, all the projects previously insered by the companies part of the network. If it's interested, by clicking a row, it will automatically receive additional informations, namely 
the description and the stake insered until then, and also it can update the stake of a project or delete the projects itself,if it's the owner of it, or just the investment made, if it's not.

**5)Add Project** The user can insert a new project requiring founds to start, and it will automatically be seen in the table.

**6)Add Message** The user can ask to other agency chiefs present in the network to fund one of its projects. That request will be automatically be seen by the receiver.

**7)View Messages** The chief agency will see, in a table, all the requests made to it. If it's interested, by clicking a row, it will automatically receive the additional information of the description, and also it can accept or decline
 the request.


# Software Architecture

MyFoundracing is a distributed application based on a centralized server. The application was developed using the Java programming language, and uses a relational database. The relational database was created using SQL language and it is managed through MySQL 8.0.17.

## Database Modeling
Lo schema ER in figura mostra la struttura relazionare del database implementato dal Mysql server dell'applicazione
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/ER.png)

Tale struttura è implementata mediante l'utilizzo di quattro tabelle 
- **Azienda**
- **Progetto**
- **Finanziamento**
- **Messaggio**

illustrate in dettaglio nel modello sottostante
![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/er_details.png)

In seguito sono riportate quattro tabelle con la spiegazione nel dettaglio dei loro campi.

### Azienda
- **nomeAzienda** - chiave primaria, si suppone che ogni azienda abbia un nome diverso.
- **urlLogo** - rappresenta il riferimento ( relativo o assoluto ) al logo dell'azienda che viene visualizzato nell'applicazione.
- **urlSito** - rappresenta il riferimento al sito web dell'azienda.
- **indirizzo** 
- **cap**
- **password** 

### Progetto
- **id** - chiave primaria, identifica univocamente il progetto nel database
- **nome** - nome del progetto assegnato dall'azienda che lo crea ( possono esistere più progetti con lo stesso nome )
- **budget** - somma di denaro che l'azienda che crea il progetto vuole ottenere attraverso l'applicazione per finanziare interamente il progetto.
- **descrizione** - descrizione descrittiva del progetto
- **azienda** - nome (nomeAzienda) dell'azienda che ha creato il progetto.

### Finanziamento
- **id** - chiave primaria, identifica univocamente il finanziamento nel database.
- **budget** - somma di denaro che l'azienda finanziatrice ha deciso di investire nel progetto finanziato.
- **azienda** - nome ( nomeAzienda ) dell'azienda che ha creato il finanziamento.
- **progetto** - identificativo ( id ) del progetto che si intende finanziare

### Messaggio
- **id** - chiave primaria, identifica univocamente il messaggio nel database.
- **mittente** - nome dell'azienda ( nomeAzienda ) che scrive (crea) il messaggio.
- **destinatario** - nome dell'azienda ( nomeAzienda ) che riceve il messaggio.
- **progetto** - identificativo ( id ) del progetto per il quale si intende chiedere un finanziamento attraverso il messaggio.
- **stake** - somma di denaro che si richiede per finanziare il progetto oggetto del messaggio.
- **data** - data di invio del messaggio.

## Class Modeling

### Class Diagram

![Class diagram](https://github.com/guidogagl/LSMDB/blob/master/img/classDiagram.png)

### Front End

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

**2)TableProjects**

This class builds the table of the application that will show all the projects entered by the various companies in the network.
It is a typical Java construct that has both a constructor in which all columns are initialized, as shown in the portion of code below,


```
setColumnResizePolicy(TableView.CONSTRAINED_RESIZE_POLICY);
    	
    	TableColumn ID_Project = new TableColumn("ID_Project"); 
    	ID_Project.setCellValueFactory(new PropertyValueFactory<>("id_project")); 
    	ID_Project.setStyle("-fx-alignment: CENTER;");
    	
    	TableColumn name_project = new TableColumn("name_project"); 
    	name_project.setCellValueFactory(new PropertyValueFactory<>("nome")); 
    	name_project.setStyle("-fx-alignment: CENTER;");
    	
    	TableColumn progress = new TableColumn("progress"); 
    	progress.setCellValueFactory(new PropertyValueFactory<>("progress")); 
    	progress.setStyle("-fx-alignment: CENTER;");
    	
    	TableColumn total_budget = new TableColumn("total_budget"); 
    	total_budget.setCellValueFactory(new PropertyValueFactory<>("budget"));
    	total_budget.setStyle("-fx-alignment: CENTER;");
    	
    	TableColumn stake = new TableColumn("stake"); 
    	stake.setCellValueFactory(new PropertyValueFactory<>("stake"));
    	stake.setStyle("-fx-alignment: CENTER;");
    	
    	TableColumn name_owner = new TableColumn("name_owner"); 
    	name_owner.setCellValueFactory(new PropertyValueFactory<>("azienda"));
    	name_owner.setStyle("-fx-alignment: CENTER;");
    	
    	
    	projectsList = FXCollections.observableArrayList();
    	setItems(projectsList);
        getColumns().addAll(ID_Project, name_project, progress, total_budget, stake, name_owner);

```

and a function that allows you to update the content visible within the table itself.

```
public void updateProjects(List<RowTableProjects> projects) {
    	projectsList.clear();
    	projectsList.addAll(projects);
    	
    }
```

**3)TableMessage**

Specular of TableProject but for messages, it is the table of the application that will show all the requests for financing received from the company that has logged in.
It also has a constructor in which all the columns are initialized


```
setColumnResizePolicy(TableView.CONSTRAINED_RESIZE_POLICY);
		
		TableColumn Id_Project = new TableColumn("ID Project"); 
		Id_Project.setCellValueFactory(new PropertyValueFactory<>("id_project")); 
		Id_Project.setStyle("-fx-alignment: CENTER;");
		
    	TableColumn Id_Message = new TableColumn("ID Message"); 
    	Id_Message.setCellValueFactory(new PropertyValueFactory<>("id")); 
    	Id_Message.setStyle("-fx-alignment: CENTER;");
    	Id_Message.setVisible(false);
		
		TableColumn Mittente = new TableColumn("Azienda Mittente"); 
    	Mittente.setCellValueFactory(new PropertyValueFactory<>("mittente")); 
    	Mittente.setStyle("-fx-alignment: CENTER;");
    	
    	TableColumn Data = new TableColumn("Data"); 
    	Data.setCellValueFactory(new PropertyValueFactory<>("data")); 
    	Data.setStyle("-fx-alignment: CENTER;");
    	
    	TableColumn Messaggio = new TableColumn("Messaggio"); 
    	Messaggio.setCellValueFactory(new PropertyValueFactory<>("messaggio")); 
    	Messaggio.setStyle("-fx-alignment: CENTER;");
    	
    	TableColumn Stake = new TableColumn("Stake"); 
    	Stake.setCellValueFactory(new PropertyValueFactory<>("stake")); 
    	Stake.setStyle("-fx-alignment: CENTER;");
    	
    	messagesList = FXCollections.observableArrayList();
    	setItems(messagesList);
        getColumns().addAll(Id_Message, Id_Project, Mittente, Data, Messaggio, Stake);

```

and a function that updates the contents of the table


```

public void updateMessages(List<RowTableMessage> messages) {
		messagesList.clear();
		messagesList.addAll(messages);
    	
    }
```

### Middle Layer

The classes have been implemented using the Java programming language.
The 'Middle Layer' includes all those classes that provide support for front end classes, but without interacting directly with the user.
These are the classes that interface directly with the backend.

Specifically, the classes of Middle Layer are:

**1) RowTableProject**

This is a typical Java construct recalcitrant the structure of the columns of the table of projects. The private fields represent the content of the various columns of the TableProgects table

```
	private final SimpleIntegerProperty id_project;
	private final SimpleStringProperty nome;
	private SimpleStringProperty progress;
	private final SimpleIntegerProperty budget;
	private SimpleIntegerProperty stake;
	private final SimpleStringProperty azienda;
```

In addition to the constructor, in which these private fields are initialized, there are also get methods necessary for filling the table


```
	public Integer getId_project() {return id_project.get();}
	public String getNome() {return nome.get();}
	public String getProgress() {return progress.get();}
	public Integer getBudget() {return budget.get();}
	public Integer getStake() {return stake.get();}
	public String getAzienda() {return azienda.get();}
```


**2)RowTableMessages**

This is the symmetrical class of RowTableProject but for messages. Even this class has a constructor in which are initialized all the private fields, each related to a column of the TableMessage table.

```
        private SimpleIntegerProperty id; 
	private SimpleIntegerProperty id_project;
	private SimpleStringProperty data;
	private SimpleStringProperty mittente;
	private SimpleStringProperty destinatario;
	private SimpleStringProperty messaggio;
	private SimpleIntegerProperty stake;
```

and the get methods used to fill the table


```
	public int getId() {return id.get();}
	public int getId_project() {return id_project.get();}
	public String getData() {return data.get();}
	public String getMittente() {return mittente.get();}
	public String getDestinatario() {return destinatario.get();}
	public String getMessaggio() {return messaggio.get();}
	public int getStake() {return stake.get();}
```


**3) Interface**

The Interface class takes care of the entire graphic component of the interface. It has a constructor that takes in input all the fields created in the class Fundracing and positions them inside the scene, setting also possible dimensions and specific characteristics.


```
public class Interface {

	Interface(Button login, TextField tf_companyName, Label table_title, TableProjects table, 
			TextArea description, TextField name_project, TextField total_budget, Button insert, Button delete,
			ImageView iv1, TextField stake, Button update, Label name_agency, Label address_agency, Label site_agency,PasswordField tf_password,
			Label l_agencyName,Label l_password, TableMessage table_message, Label l_stake, Label l_description, Label l_total_budget,
			Label l_project_name, Label messages_received, Button accept, Button refuse, Label l_description_message, TextArea description_message,
			TextField stake_message, TextField project_message, Label l_stake_message, Label l_project_message, Button send,
			ChoiceBox choice_agency, Label message_receiver)

```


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

**5) RegistrationForm**

The main aim of class RegistrationForm is to provide the user with a mechanism to insert all the information concerning its agency, in order to joint the foundraising scheme. Checks are performed on all the inserted data before allowing the insert, that is:


- The agency musn't already be enrolled with the same business name in the network.
- The entered information regarding the password, in fields _password_ and _confirm password_ of the form, must coincide. In return, the class will provide the user with a mechanism to insert the password without showing the single characters;
- The ZIP code, as for the specifi constraints given to attribute _cap_ in the scheme of table _Agenzia_, must be a numeric sequence.
- All fields must be filled before submitting the form.



### Back End
Le classi sono state strutturate usando il linguaggio Java 

![archetture diagram](https://github.com/guidogagl/LSMDB/blob/master/img/backend_diagram.png)

Il meccanismo software è stato implementato così per nascondere del tutto a DepositoDati qualsiasi informazione relativa alla connessione al database che è lasciata così unicamente a Connect.

Nello specifico DepositoDati fornisce una serie di metodi application-dependent per interrogare il database e restituire al front-end le informazioni di cui ha bisogno. In questo modo virtualizza il database specifico che supporta l'applicazione.

Connect invece virtualizza un database generico e fornisce metodi per connettersi in maniera sicura al database, chiudere la connessione ed effettuare una query passandole semplicemente il codice sql.

Il metodo classico con il quale DepositoDati interroga il database consiste nello scrivere la query desiderata dall'utente, costruire un'istanza di Connect, chiamare un metodo di Connect e chiudere la connessione:

```
 String sql = " SELECT * FROM ANYWHERE ; ";
 Connect conn = new Connect();
 
 List<Vector<String>> result = conn.query(sql, numeroColonneTabellaResult);
 
 conn.close();
```
Le istanze di Connect si costruiscono creando una connessione con il database, che viene effettuata con parametri statici password, username e SSL. Per garantire una connessione sicura con la base di dati la variabile SSL è settata con la restrizione più forte "require=TRUE".

Connect realizza da sola tutto il livello di back-end dell'applicazine. Per questo vede unicamente la base di dati ed è completamente svincolata da tutto il resto.

La classe fornisce sostazialmente due metodi pubblici in overload per effettuare query sul database. Il primo effettua query classiche attraverso la classe Statement, il secondo prepara le query per rendere rendere efficienti le chiamate multiple attraverso la classe Prepared Statement.

Il modo classico di effettuare una query per Connect è quello di creare lo statement, eseguire la query, effettuare un fetch del risultato e chiudere lo statement.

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
Nel caso in cui la tabella risultante fosse priva di colonne la funzione prevede un'ottimizzazione evitando di effettuare il fetch del risultato.

Il fetch del risultato è inserito in una lista di vettori di stringhe prima di chiudere lo stmt perchè dopo aver fatto questo si perderebbero i ResultSet. L'unica alternativa a effettuare il fetch dei risultati sarebbe mischiare middle-layer e back-end creando gli stmt al livello di DepositoDati. Per evitare questo si è optato per questa implementazione.
			   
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
Nel caso in cui si voglia effettuare una chiamata con statement di tipo PreparedStatement, Connection riconosce il tipo della variabile da settare attraverso la direttiva StringUtils.isStriclyNumeric(), per questo motivo in tutta l'applicazione devono essere effettuati dei controlli sui tipi per evitare che compilando campi corrispondenti a stringhe, l'utente inserisca valori numerici, che verrebbero riconosciuti erroneamente da Connection e provocherebbero errori nel database.


# Implementation

## Database Implementation (JPA)

# jpaConnect
JpaConnect is a package containing three classes (_DepositoDati_, _FundracingManager_, _FundracingEntityManager_) which act as intermediaries between package _application_ and package _jpaEntities_.
Class _DepositoDati_ operates closest to the front-end layer and shields from class Fundracing the other two classes, as _Fundracing_ will only use instances of _FundracingManager_ (and through a deference mechanism, of _FundracingEntityManager_) through _DepositoDati_. On the other hand, _DepositoDati_ relies on a reference to _FundracingManager_, a private attribute of its, to interact with FundracingEntityManager, which operates closest to jpaEntities and thus the bottom part of the backend layer.

![jpaConnect Class Scheme](https://github.com/guidogagl/LSMDB/blob/master/img/jpaConnect-1.png)


**1) DepositoDati**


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

**2) FundracingManager**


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
**3) FundracingEntityManager**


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
```
public <T> T read(Class<T> tableClass, int id) 
```
is invocked for fetching elements identified by an int. The read operation is carried out in a similar manner inside _FundracingEntityManager_'s methods provided for it, with the _type_ of _id_ being the only discriminant:

```
m.getTransaction().begin();
result  =  em.find(tableClass, id); 
```

Deletion is handled in a similar way, with a discrimination on the _type_ of the identifier. The mechanism remains the same: 

```
em.getTransaction().begin();
T old = em.getReference(type, id);
em.remove( old );
em.getTransaction().commit();
return old;
```
# jpaEntities

![jpaEntities](https://github.com/guidogagl/LSMDB/blob/master/img/jpaEntities.jpg)

In the perspective of rearranging the data management mechanism of the relational database underneath the application layer, it has been chosen to implement a package _jpaEntities_, exploiting one of the nodal feautures of JPA, that is the concept of _entity_.
An _entity_ is a Java object which correspond to one table stored in the database. The attributes of each scheme are usually transposed to  attributes of the class, with added notation to specify their role database-wise (e.g. wheter they were a primary key (_@Id_) or just a plain one (_@Basic_). It is also possible to note characteristcs about their relative columns in the database (_@Columns_) and in which relations the entity stands with the others present in the enviroment (respectevily, _@ManytoMany, @OneToMany, @ManytoOne_). If we required of one or more values set not to be stored persistently, we ought to add the notation _@Transient_ to each and every of the concerned attributes.
As entities are also _classes_, methods of the class can also be specified, not only _setters_ and _getters_ for the attributes, but also for equality checks between instances of the same class.
Annotation @Table specifies the _primary_ table of the entity. Default values are provided for by _javax.persistence_ for each possible parameter of the specification.
All the entities are managed in the overlaying layer by instances of the classes of the _jpaConnect_ package.
The framework _Hibernate_ is used as to guarantee persistency, as it allows the representation of database objects inside a Java applicative.

![schema ent](https://github.com/guidogagl/LSMDB/blob/master/img/entities.jpg)

**1)AgenziaEntity**

Class _AgenziaEntity_ represents the table _Agenzia_ in the database, as specified by annotation _@Table_. The _name_ of the table in the database is _azienda_ and it is noted that it belongs to schema _esercizio1_. Its _catalog_ has default value "".

```
@Table(name = "azienda", schema = "esercizio1", catalog = "")

```
Its private attributes:

```
private String nomeAzienda;
private String urlLogo;
private String urlSito;
private String indirizzo;
private Integer cap;
private String password;
```
will correspond to columns in the database:
```
@Id
@Column(name = "nomeAzienda", nullable = false, length = 500)
```
Indicates that the column identified by string "nomeAzienda", whose values for each record of the table may no be _null_, is a primary key for the scheme. Let us note that the corrispondence between the identifier of the column and the one of the relative attribute is casual, as they could have different names.
```
@Id
@Column(name = "nomeAzienda", nullable = false, length = 500)
```
The non primary attributes, e.g. _urlLogo_, may hold a null values, and thus the _nullable_ parameter is set to _true_.
```
@Basic
@Column(name = "urlLogo", nullable = true, length = 500)
```
Length, as in the case of attribute _cap_, does not need to be specified.
```
@Basic
@Column(name = "cap", nullable = true)
```

_Getter_ and _setter_ methods are specified for each and every attribute, for retrieval and update purposes.
```
    public String getNomeAzienda() {return nomeAzienda;}
    public void setNomeAzienda(String nomeAzienda) {this.nomeAzienda = nomeAzienda;}
    public String getUrlLogo() {return urlLogo;}
    public void setUrlLogo(String urlLogo) {this.urlLogo = urlLogo;}
    public String getUrlSito() {return urlSito;}
    public void setUrlSito(String urlSito) {this.urlSito = urlSito;}
    public String getIndirizzo() {return indirizzo;}
    public void setIndirizzo(String indirizzo) {this.indirizzo = indirizzo;
    public Integer getCap() {return cap;}
    public void setCap(Integer cap) {this.cap = cap;}
    public String getPassword() {return password;}
    public void setPassword(String password) {this.password = password;}
```
**2)ProgettoEntity**

The entity corresponds to table _progetto_ in the database, that is to a project presented by a company belonging to the _azienda_ table. As it can be seen on the relationship model above, to one _azienda_ correspond many or more projects, or, conversely, each project corresponds to one and only _azienda_, but there might be many of them.

As usual, it is specified that class _ProgettoEntity_ is an _@Entitty@_ corresponding to a table in _schema_ "esercizio1" named progetto.

```
@Entity
@Table(name = "progetto", schema = "esercizio1", catalog = "")
```
The private attributes of the class:
```
    private int id;
    private String nome;
    private String descrizione;
    private Integer budget;
    private AziendaEntity azienda;
``` 
are coupled in the keys of the table, with the aforementioned syntax. 
Between _ProgettoEntity_ and _AziendaEntity_ exist a _@ManyToOne_ relationship, through the "id_azienda" field. Since the relation lies on the value of that attribute, which is primary key for _azienda_, it is a _@JoinColumn _ whose values cannot be null. The _fetch_ strategy related to the relationship is set to _lazy_.
``` 
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "azienda_id", nullable = false)
``` 
For the primary key of table _progetto_, that is the unique numerical identifier, the values are automatically generated in a self-incremental way, as noted in the value of parameter _strategy_ in annotation _@GeneratedValue_:
```
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
```
Similarly, all the other columns of the table are defined:
```
    @Basic
    @Column(name = "nome", nullable = true, length = 500)
```
```
   @Basic
   @Column(name = "budget", nullable = true)
```
```
    @Basic
    @Column(name = "descrizione", nullable = true, length = 500)
```
with their corrispective _getter_ and _setter_ methods:
```
    public AziendaEntity getAzienda(){ return this.azienda ;};
    public void setAzienda(AziendaEntity _azienda){ this.azienda = _azienda; };
    public int getId() { return id;}
    public void setId(int id) { this.id = id;}
    public String getNome() { return nome;}
    public void setNome(String nome) { this.nome = nome;}
    public Integer getBudget() { return budget;}
    public String getDescrizione() { return descrizione;}
    public void setDescrizione(String descrizione) { this.descrizione = descrizione;}
```
A method for asserting _equality_ between two instances of class _ProgettoEntity_ is defined by @Override, as well as a method for hashing the attributes of the class.


## Class Implementation 

### Backend
Le classi sono state strutturate usando il linguaggio Java 

![archetture diagram](https://github.com/guidogagl/LSMDB/blob/master/img/class_diagram1.png)

**Connect**


Attributi privati
- **username : String = root** 
- **password : String = root**
- **SSL : String =  &requireSSL=true**
- **connStr: String**
- **conn : Connection = null**

Metodi privati
- **fetchRows(Result, int) : List<Vector<String>>** - prende il result set di una query insieme al numero di colonne della tabella di result ed esegue il fetch del risultato su una lista che restituisce 

Metodi pubblici
- **Connect()** - costruttore, crea una connessione di tipo Connection con il database che assegna all'attributo privato conn
- **close()** - chiude la connessione istanziata dall'attributo privato conn
- **query(String, int): List<Vector<String>>** - esegue una query passata per argomento e restituisce il result set in una lista. Il numero di colonne della tabella del result è passato come argomento.
- **query(String, int, Vector<String>): List<Vector<String>>** - metodo in overload con il precedente che esegue una query attraverso un preparedStatement. I dati da assegnare al prepared statement sono passati come argomento.


**DepositoDati**


Attributi privati
- **conn : Connect = null**

Metodi privati
- **getRowTableProjects(String, Vector<string>):List<RowTableProjects>** 
- **getRowTableMessage(String, Vector<string>):List<RowTableMessage>**

Metodi pubblici
- getProjects(String, Vector<string>):List<RowTableProjects>
- getMessage(String, Vector<string>):List<RowTableMessage>
- getDescriptionMessage(int):String
- getSommaStakes(int):int
- getProgress(int):double
- getProjectsWithoutStake:List<RowTableProjects>
- insertProject(Vector<String> val): void
- iAmOwner(int, String): boolean
- myStake(String, int): Boolean
- deleteProject(int):void
- getAgency(String, String): Vector<String>
- getDescriptionProject(int): String
- deleteMyStake(int, String): void
- updateStake(int, String, int): void





# RegistrationForm


Class _RegistrationForm_ extends class _JFrame_ from _javax.swing_ package.


Package-visibility attributes:


-**nameAgency:Label**
-**address:JLabel**
-**ZIP:JLabel**
-**password:JPasswordField**
-**confirm_password:JPasswordField**
-**name_field:JTextField**
-**address_field:JTextField**
-**ZIP_field:JTextField**
-**url:JTextField**
-**insertUrl:JLabel**
-**urlLogo:JLabel**
-**urlLogo_field:JTextField()**

Private attributes


-**submit:JButton**
-**discard:JButton**
-**deposito:DepositoDati**

Public attribute


-**interfaccia:Interface**

Public methods

- **subimit(void):JButton
- **discard(void):JButton**
-  **public RegistrationForm()** - the constructors sets the events associated with the _submit_ and _discard_ buttons and delegates the setting of its view to its instance of class _Interface_. 


# Interface

Metodi pubblici

- **Interface(RegistrationForm)** - overridden constructor as to set up the layout parameters of an instance of class _RegistrationForm_.

#DepositoDati

- **getAgency(String):Vector<String>** - is an overridden method to check whether the inserted agency is already in the system or not.
- **insertAgency(Vector<String>):void** - inserts a new agency in the network.

