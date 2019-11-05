# 1 - 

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
