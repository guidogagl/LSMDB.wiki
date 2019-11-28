# Design entities

## Entities in the system
Analyzing the lifecycle of our application and its use cases, one may identify the following as the most poignant components of the system:
* **Azienda**: it represents the _agencies_ using the application and interacting in the network.
* **Progetto**: it represents the _projects_ created by one agency and  which the network of companies can fund.
* **Finanziamento**: it represents the _fundings_ given to a specific project by an agency.
* **Messaggio**: it represents the _messages_ containing a funding request for a specific project which one agency sends to another one; this request may be either accepted or discarded.

These elements are intertwined by some relationships:

* Each _agency_ may present more than one projects (or none) to the network, whereas each project has one and only one agency as a creator.
* Each _message_ is related to a _couple_ of agencies, one that sends the message and one that receives it. Each agency may send and receive many messages (or even none). Moreover, each message is related to one and only one specific project, while a project may have many (or no) messages about itself.
* Each _funding_ is presented by one agency with respect to one project. Each agency may present (or not) one or more fundings for a specific project, which in return may be financed by different agencies, as well as not having any funding.

## Translation to Java model


An Entity in JPA represents a table that is saved into the database and each instance of an Entity represents a row of that table. 

The implementation of JPA has led  to the writing of four different JPA Entities (AziendaEntity, ProgettoEntity, FinanziamentoEntity, MessaggioEntity). For each Entity  unidirectional relationships, instead of bidirectional ones, have been employed in order to optimize the use of client-side memory. The 1:N relationships in our database have been translated using the @ManyToOne notation. In this way is possible to map a foreign key in the child entity, so that it has a reference to the parent entity.
@ManyToOne annotations may be found in the following entities: FinziamentoEntity, MessaggioEntity and ProgettoEntity.

In the FinancingEntity class you can find a foreign key that refers to the primary key of the 'progetto' table. In this case there are situations, when you want to access a project, in which you are not interested in the funding made on it. For this reason we prefer to make an additional call to the 'funding' table in the database, using the project_id field, when we want to go back to the funding for the specified project, rather than maintaing in the memory the list of funding for each project. 

**1) AgenziaEntity**
Class _AziendaEntity_ represents the agencies interacting in the network.
Each agency should have a unique business name and upon registration it should provide, other than a password, its physical contact information (address and ZIP code) as well as Web identification data (its website and a visual logo).

In the Java code, this is translated to the following:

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
Indicates that the column identified by string "nomeAzienda", whose values for each record of the table may no be _null_, is a primary key.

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

The entity corresponds to table _progetto_ in the database, that is to a project presented by a company belonging to the _azienda_ table. 
From a logical point of view, each project should be uniquely identified by an id; in a human-friendly modelisation, a natural-language comprehensible name is provided, as well as a description of its aims. The agency presenting is specified, as well as the budget to be matched in the network.

As what regards the intertwining between a project and its agency, in ProgettoEntity the @ManyToOne annotation allows the creation a foreign key related to the primary key of the 'azienda' table, so as to translate the relationship 1:N between the tables 'azienda' and 'progetto'.
In this case we have decided to use a unidirectional relationship to avoid having to create, within AziendaEntity, a list containing all the projects created by the company. For our purposes, in fact, every time we want to get all the information about a company, we are not also interested in getting the list of projects created by it. 
Instead of using such a list, which would slow down performance in terms of client-side memory if the company has created many projects, we prefer to make an extra access to the database whenever we want to know if a particular project belongs or not to a specific company.

The private attributes of the class are:
```
    private int id;
    private String nome;
    private String descrizione;
    private Integer budget;
    private AziendaEntity azienda;
``` 
The @ManyToOne relationship is flagged in this way:
``` 
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "azienda_id", nullable = false)
``` 
For the primary key of table _progetto_, that is the unique numerical identifier, the values are automatically generated in a self-incremental way, as noted in the value of parameter _strategy_ in annotation _@GeneratedValue_:
```
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
```
Similarly, all the other columns of the table are defined as follows:
```
   @Basic
   @Column(name = "nome", nullable = true, length = 500)

   @Basic
   @Column(name = "budget", nullable = true)

   @Basic     
   @Column(name = "descrizione", nullable = true, length = 500)
```
with their corresponding _getter_ and _setter_ methods:
```
    public AziendaEntity getAzienda(){ return this.azienda ;}
    public void setAzienda(AziendaEntity _azienda){ this.azienda = _azienda; }
    public int getId() { return id;}
    public void setId(int id) { this.id = id;}
    public String getNome() { return nome;}
    public void setNome(String nome) { this.nome = nome;}
    public Integer getBudget() { return budget;}
    public String getDescrizione() { return descrizione;}
    public void setDescrizione(String descrizione) { this.descrizione = descrizione;}
```

One may note that there is not need to keep the list of all messages sent for each project. This is because when, for example, it is needed to show the information about each project in the ProjectsTable table, there is no interest in finding the messages sent for each project.

**3) FinanziamentoEntity**

Class _FinanziamentoEntity_ represents the funding.
Each funding should be identified by a unique id. The agency presenting it, the project to which it is devolded and its entity (that is, the actual amount of the share) should be specified.

This is translated to the following Java code:
Its private attributes, drawn from the fields of the corresponding table, are:

```
    private int id;
    private Integer budget;
    private AziendaEntity azienda;
    private ProgettoEntity progetto;
```
It holds a @ManyToOne relationship with _AziendaEntity_ mapped on field "azienda_id" in the scheme of the tables, which corresponds to attribute azienda:AziendaEntity in the Java class. As before, the _fetch_ mechanism is set to _lazy_.
```
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "azienda_id", nullable = false)
```
The @ManyToOne relationship with _ProgettoEntity_ is linked to the field "progetto_id", once again loaded in a _lazy_ way.

```
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "progetto_id", nullable = false)
```
Its primary key is field "id", which is auto-generated with a self-incremental mechanism, as it can be seen on the annotation specifications:
```
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
```
The other non-primary fields are defined as in the previous cases:
```
    @Basic
    @Column(name = "budget", nullable = true)
```
_Getter_ and _setter_ methods are definded for all the attributes of the class:
```
    public AziendaEntity getAzienda(){ return this.azienda ;}
    public void setAzienda(AziendaEntity _azienda){ this.azienda = _azienda; }
    public ProgettoEntity getProgetto(){ return this.progetto ;}
    public void setProgetto(ProgettoEntity _progetto){ this.progetto = _progetto; }
    public int getId() { return id;}
    public void setId(int id) { this.id = id;}
    public Integer getBudget() { return budget;}
    public void setBudget(Integer budget) { this.budget = budget;}
```

As it can be noted in the listing above, in the FinancingEntity class it is possible to find a foreign key referring to the primary key of the 'progetto' table.
In the cycle of life of the application there are situations, when the user may want to access a project, in which he's are not interested in the fundings made on it. For this reason we prefer to make an additional call to the 'funding' table in the database, using the project_id field, when we want to go back to the funding for the specified project, rather than maintaing in the memory the list of funding for each project. 

**4) MessaggioEntity**

Class _MessaggioEntity_ contains information regarding the messages sent in the network, that is the text, the stake requested, the sender and the receiver, the project it refers to and the date in which the message was sent. It should be identified univocally by a numerical id.

Which translates to the following private attributes:
```
    private int id;
    private String testo;
    private int stake;
    private Date data;
    private AziendaEntity destinatario;
    private AziendaEntity mittente;
    private ProgettoEntity progetto;
```
Let us note that MessaggioEntity contains three external keys, one relating to the sender company, one relating to the receiving company and one relating to the project for which financing is being requested. For the purposes of our application it is not necessary to let companies know which messages are sent, so there is no need to keep this information in memory. 

```
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "destinatario_id", nullable = false)

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "mittente_id", nullable = false)

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "progetto_id", nullable = false)
```
The primary key of the table is the identificator _id_ of the message, and it has to be auto-generated and self-incremented, as specificated in the paramenters of the _@GeneratedValue_ annotation: 
```
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
```
The other non-primary keys of the table are defined in the usual way:
```
    @Basic
    @Column(name = "testo", nullable = false, length = 500)

    @Basic
    @Column(name = "stake", nullable = false)
   
    @Basic
    @Column(name = "data", nullable = false)
``` 
The usual getter and setter methods are provided.

Let us note that with regard to the messages received from each company, to get the list, we should still access the database and get, in addition to the desired list, all the other information about the company (useless for updating the table Message Table). So we prefer to access the database, using the name of the company that has logged in, rather than bring with us unnecessary information and update it constantly.

## SQL modelization

From the syntax of the JPA implementation of the entities, it is quite natural to extrapolate the scheme of the corresponding ER scheme from the system at hand:

![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/ER.png)

Feature analysis brings to define the following keys for each table:

**1) Agenzia**

- **nomeAzienda** - each company is supposed to have a different name.
- **cap**
- **indirizzo** 
- **password** 
- **urlLogo** - represents the reference (relative or absolute) to the company logo that is displayed in the application.
- **urlSito** - represents the reference to the company's website.

**2) Progetto**
- **id** -  primary key, uniquely identifies the project in the database
- **budget** - sum of money that the company that creates the project wants to obtain through the application to finance the entire project.
- **descrizione** - description of the project
- **nome** - name of the project. It is assigned by the company that creates it ( there may be several projects with the same name )
- **azienda_id** - name (companyName) of the company that created the project. It is a _foreign key_.

**3) FinanziamentoEntity**

- **id** -  primary key, uniquely identifies the funding.
- **budget** - amount of money that the financing company has decided to invest in the financed project.
- **azienda** - name (nameCompany) of the company that created the financing. It is a foreign key.
- **progetto** - identification ( id ) of the project to be financed. It is a foreign key.

**4) FinanziamentoEntity**

   * id -  primary key, uniquely identifies the message in the database.
   * mittente - name of the agency (companyName) that writes (creates) the message. It is a foreign key.
   * destinatario - name of the company (companyName) receiving the message. It is a foreign key.
   * progetto - identification ( id ) of the project for which you intend to apply for funding through the message. It is a foreign key.
   *  testo - textual description of the message
   *  stake - the amount of money required to finance the project that is the subject of the message.
   *  data - date the message was sent.


Which, after carefully anaklysing, the features analysed above for each _table_, brings us to this JPA-oriented implementation:

![JPA ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/JPA_ER_Diagram.png)


