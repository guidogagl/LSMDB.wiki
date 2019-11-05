# 1 - To deepen the knowledge of how handling one-to-many and many-to-many relationships


[JPA Tutorial](https://github.com/guidogagl/LSMDB/blob/master/JPA_Tutorial.pdf "JPA Tutorial Presentation PDF")

# 2 - Application Overview

My Fundraicing is an application that allows the users to connect to a network of companies, allowing them to participate in a fundraising program for co-financed projects.

A company that wants to join the network can register itself by pressing the register button and then filling in the registration form, where they are asked for their private informations such as company name, password, address, cap, url of their site and url of the proptio logo.

When the application is launched, the list of the projects in the network is shown to the user inside the NetworkProjects table. After the user has logged in, the table also shows the funding it has made for the various projects. The user can then decide to modify one of its financing, by increasing or decreasing the stake, or to finance a new project.

The user also has the possibility to insert a new project into the network, using the fields below the NetworkProjects table.

The application also allows the user to view the list of messages received from other companies, containing requests of funding for specific projects. The user can then decide to accept a received request, financing the project with the required stake, or to refuse it.

The user also has the possibility to send a new message to a company, asking it to finance one of its project with a certain stake, specified in the message.

# 3 - Actors and Requirements

## Main actors

**Agency chief** : the actors of our application are the agency chiefs, interested in monitoring the projects and the requests in the network

## Non-functional requirements

The system has to perform, every 15 seconds, the following operations:

**(i)** Real-time fetching of the projects insered in the network by all the agencies and consequential update of the personal project table

**(ii)** Real-time fetching of the requests received by the agency that logged in and their insertion in the message table

**(iii)** Real-time fetching of new agencies subscribed in the network 

## Functional requirements

The system has to allow the users to carry out basic functions such as:

**(i)** to login

**(ii)** to register

**(iii)** to read projects, request messages or companies

**(iv)** to insert, accept or refuse request messages

**(v)** to insert or update a project, delete a project if it's the owner or delete its stake on it if it's not

The fundracing application has to manage several projects, with relative informations, insered by a network of agencies

# 4 - UML Diagram of Use Cases

![archetture diagram](https://github.com/guidogagl/LSMDB/blob/master/img/useCaseDiagram.png)

The application provides to the user six different main functionalities:

**1)Login** The user can, by inserting the username and password, confirm its identity and access to private informations

**2)Registration** By filling in a predeterminated form, the user can register its agency inside the network and from now on have an active part in financing other projects and receive funds for its own

**3)Browse Agencies** The agencies in the database will be browsed and visualized in the specific field by the user

**4)Browse Projects** The chief agency will see, in a table, all the projects browsed and previously inserted by the companies part of the network. If it's interested, by clicking a row, it will automatically receive additional informations, namely the description and the stake insered until then, and also it can update the stake of a project or delete the projects itself,if it's the owner of it, or just the investment made, if it's not.

**5)Add Project** The user can insert a new project requiring funds to start, and it will automatically be seen in the table.

**6)Add Request** The user can ask to other agency chiefs present in the network to fund one of its projects. That request will be automatically seen by the receiver.

**7)Browse requests** The chief agency will see, in a table, all the requests made to it. If it's interested, by clicking a row, it will automatically receive the additional information of the description, and also it can accept or decline the request.

# 5 - UML Diagram of Analysis Classes

![JPA Diagram](https://github.com/guidogagl/LSMDB/blob/master/img/classDiagramText.png)

# 6 - ER Diagram

## Database Implementation (MySQL)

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
- **testo** - description of the message
- **stake** - the amount of money required to finance the project that is the subject of the message.
- **data** - date the message was sent.


## Database Implementation (JPA)

The implementation of JPA has led us to the writing of four different JPA Entities (AziendaEntity, ProgettoEntity, FinanziamentoEntity, MessaggioEntity). The resulting schema, represented in the following image, will conserve the relationships between the tables, but the attribute names inside of them will be different than the MySql schema.


![JPA ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/JPA_ER_Diagram.png)


Below are the four tables with detailed explanations of their fields.

### Azienda
- **nomeAzienda** - primary key, each company is supposed to have a different name.
- **cap**
- **indirizzo** 
- **password** 
- **urlLogo** - represents the reference (relative or absolute) to the company logo that is displayed in the application.
- **urlSito** - represents the reference to the company's website.


### Progetto
- **id** - primary key, uniquely identifies the project in the database
- **budget** - sum of money that the company that creates the project wants to obtain through the application to finance the entire project.
- **descrizione** - description of the project
- **nome** - name of the project. It is assigned by the company that creates it ( there may be several projects with the same name )
- **azienda_id** - name (companyName) of the company that created the project.

### Finanziamento
- **id** - primary key, uniquely identifies the funding in the database.
- **budget** - amount of money that the financing company has decided to invest in the financed project.
- **azienda_id** - name (nameCompany) of the company that created the financing.
- **progetto_id** - identification ( id ) of the project to be financed

### Messaggio
- **id** - primary key, uniquely identifies the message in the database.
- **data** - date the message was sent.
- **stake** - the amount of money required to finance the project that is the subject of the message.
- **testo** - description of the message
- **destinatario_id** - name of the company (companyName) receiving the message.
- **mittente_id** - name of the company (companyName) that writes (creates) the message.
- **progetto_id** - identification ( id ) of the project for which you intend to apply for funding through the message.



An Entity in JPA represents a table that is saved into the database and each instance of an Entity represents a row of that table. 
 
For each Entity we have decided to use unidirectional relationships, instead of bidirectional, in order to optimize the use of client-side memory. The 1:N relationships in our database have been translated using the @ManyToOne notation. In this way is possible to map a foreign key in the child entity, so that it has a reference to the parent entity.
You can find @ManyToOne annotations in the Entities FinancingEntity, MessaggioEntity and ProgettoEntity.

In the FinancingEntity class you can find a foreign key that refers to the primary key of the 'progetto' table. In this case there are situations, when you want to access a project, in which you are not interested in the funding made on it. For this reason we prefer to make an additional call to the 'funding' table in the database, using the project_id field, when we want to go back to the funding for the specified project, rather than maintaing in the memory the list of funding for each project. 

In ProgettoEntity the @ManyToOne annotation allows you to create a foreign key related to the primary key of the 'azienda' table, so as to translate the relationship 1:N between the tables 'azienda' and 'progetto'. in this case we have decided to use a unidirectional relationship to avoid having to create, within AziendaEntity, a list containing all the projects created by the company. For our purposes, in fact, every time we want to get all the information about a company, we are not also interested in getting the list of projects created by it. 
Instead of using such a list, which would slow down performance in terms of client-side memory if the company has created many projects, we prefer to make an extra access to the database whenever we want to know if a particular project belongs or not to a specific company.

Finally, MessaggioEntity contains three external keys, one relating to the sender company, one relating to the receiving company and one relating to the project for which financing is being requested. For the purposes of our application it is not necessary to let companies know which messages are sent, so there is no need to keep this information in memory. 
With regard to the messages received from each company, to get the list, we should still access the database and get, in addition to the desired list, all the other information about the company (useless for updating the table Message Table). So we prefer to access the database, using the name of the company that has logged in, rather than bring with us unnecessary information and update it constantly.

Finally, within the ProjectEntity table, we do not need to keep the list of all messages sent for each project. This is because when, for example, we need to show the information about each project in the ProjectsTable table, we are not interested in the messages sent for each project.


## Database Implementation (Key-Value)
### Feasibility Study 

We have conducted a feasibility study to decide if it was appropriate to implement, at least partially, our database though key value.


[Feasibility Study](https://github.com/guidogagl/LSMDB/blob/master/FeasibilityStudy.pdf "Feasibility Study Presentation PDF")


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



# 7 - Implementation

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


# 9 - Manual of Usage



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





