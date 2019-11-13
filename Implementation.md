# Software Architecture

### Software Architecture-JDBC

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