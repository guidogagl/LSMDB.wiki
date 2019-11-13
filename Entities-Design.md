## Database Explanation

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

An Entity in JPA represents a table that is saved into the database and each instance of an Entity represents a row of that table. 
The implementation of JPA has led us to the writing of four different JPA Entities (AziendaEntity, ProgettoEntity, FinanziamentoEntity, MessaggioEntity). For each Entity we have decided to use unidirectional relationships, instead of bidirectional, in order to optimize the use of client-side memory. The 1:N relationships in our database have been translated using the @ManyToOne notation. In this way is possible to map a foreign key in the child entity, so that it has a reference to the parent entity.
You can find @ManyToOne annotations in the Entities FinancingEntity, MessaggioEntity and ProgettoEntity.

In the FinancingEntity class you can find a foreign key that refers to the primary key of the 'progetto' table. In this case there are situations, when you want to access a project, in which you are not interested in the funding made on it. For this reason we prefer to make an additional call to the 'funding' table in the database, using the project_id field, when we want to go back to the funding for the specified project, rather than maintaing in the memory the list of funding for each project. 

In ProgettoEntity the @ManyToOne annotation allows you to create a foreign key related to the primary key of the 'azienda' table, so as to translate the relationship 1:N between the tables 'azienda' and 'progetto'. in this case we have decided to use a unidirectional relationship to avoid having to create, within AziendaEntity, a list containing all the projects created by the company. For our purposes, in fact, every time we want to get all the information about a company, we are not also interested in getting the list of projects created by it. 
Instead of using such a list, which would slow down performance in terms of client-side memory if the company has created many projects, we prefer to make an extra access to the database whenever we want to know if a particular project belongs or not to a specific company.

Finally, MessaggioEntity contains three external keys, one relating to the sender company, one relating to the receiving company and one relating to the project for which financing is being requested. For the purposes of our application it is not necessary to let companies know which messages are sent, so there is no need to keep this information in memory. 
With regard to the messages received from each company, to get the list, we should still access the database and get, in addition to the desired list, all the other information about the company (useless for updating the table Message Table). So we prefer to access the database, using the name of the company that has logged in, rather than bring with us unnecessary information and update it constantly.

Finally, within the ProjectEntity table, we do not need to keep the list of all messages sent for each project. This is because when, for example, we need to show the information about each project in the ProjectsTable table, we are not interested in the messages sent for each project.


The resulting schema, represented in the following image, will conserve the relationships between the tables, but the attribute names inside of them will be different than the MySql schema.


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




 





