# jpaEntities

![jpaEntities](https://github.com/guidogagl/LSMDB/blob/master/img/jpaEntities.jpg)

In the perspective of rearranging the data management mechanism of the relational database underneath the application layer, it has been chosen to implement a package _jpaEntities_, exploiting one of the nodal feautures of JPA, that is the concept of _entity_.
An _entity_ is a Java object which correspond to one table stored in the database. The attributes of each scheme are usually transposed to  attributes of the class, with added notation to specify their role database-wise (e.g. wheter they were a primary key (_@Id_) or just a plain one (_@Basic_). It is also possible to note characteristcs about their relative columns in the database (_@Columns_) and in which relations the entity stands with the others present in the enviroment (respectevily, _@ManytoMany, @OneToMany, @ManytoOne_). If we required of one or more values set not to be stored persistently, we ought to add the notation _@Transient_ to each and every of the concerned attributes.
As entities are also _classes_, methods of the class can also be specified, not only _setters_ and _getters_ for the attributes, but also for equality checks between instances of the same class.
Annotation @Table allows you to specify the details of the table that will be used to persist the entity in the database. All the entities are managed in the overlaying layer by instances of the classes of the _jpaConnect_ package.
The framework _Hibernate_ is used as to guarantee persistency, as it allows the representation of database objects inside a Java applicative.


**1)AziendaEntity**

Class _AziendaEntity_ represents the table _Azienda_ in the database, as specified by annotation _@Table_. The _name_ of the table in the database is _azienda_ and it is noted that it belongs to schema _esercizio1_. Its _catalog_ has default value "".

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

The entity corresponds to table _progetto_ in the database, that is to a project presented by a company belonging to the _azienda_ table. As it can be seen on the relationship model above, to one _azienda_ correspond zero or many projects.

This entity corresponds to the table _progetto_ in the database.

```
@Entity
@Table(name = "progetto", schema = "esercizio1", catalog = "")
```
The private attributes of the class are:
```
    private int id;
    private String nome;
    private String descrizione;
    private Integer budget;
    private AziendaEntity azienda;
``` 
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
3) FinanziamentoEntity
Class _FinanziamentoEntity_ maps the table "finanziamento". 
```
@Table(name = "finanziamento", schema = "esercizio1", catalog = "")
```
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
As in the case of _ProgettoEntity_, _hash_ and _equals_ methods are overridden from class _Object_.

4) MessaggioEntity
Class _MessaggioEntity_ maps table "messaggio" in the databases. It contains information regarding the messages sent in the network, that is the text, the stake requested, the sender and the receiver, the project it refers to and the date in which the message was sent. 
```
@Entity
@Table(name = "messaggio", schema = "esercizio1", catalog = "")
```
Its private attributes are:
```
    private int id;
    private String testo;
    private int stake;
    private Date data;
    private AziendaEntity destinatario;
    private AziendaEntity mittente;
    private ProgettoEntity progetto;
```
The entity holds a @ManyToOne relationship with both the receiver and the sender of the message, respectively mapped by fields "destinatario_id" and "mittente_id":
```
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "destinatario_id", nullable = false)
```
```
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "mittente_id", nullable = false)
```
Moreover, there might be multiple messages related to the same project, and thus the underlying @ManyToOne relationship between _MessaggioEntity_ and _ProgettoEntity_, held in field "progetto_id" of the table, is expressed in this way: 
```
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
```
```
    @Basic
    @Column(name = "stake", nullable = false)
```
```    
    @Basic
    @Column(name = "data", nullable = false)
``` 
As usual, _equals_ and _hash_ from Object are overridden.