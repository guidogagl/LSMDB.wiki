# jpaEntities

![jpaEntities](https://github.com/guidogagl/LSMDB/blob/master/img/jpaEntities.jpg)

In the perspective of rearranging the data management mechanism of the relational database underneath the application layer, it has been chosen to implement a package _jpaEntities_, exploiting one of the nodal feautures of JPA, that is the concept of _entity_.
An _entity_ is a Java object which correspond to one table stored in the database. The attributes of each scheme are usually transposed to  attributes of the class, with added notation to specify their role database-wise (e.g. wheter they were a primary key (_@Id_) or just a plain one (_@Basic_). It is also possible to note characteristcs about their relative columns in the database (_@Columns_) and in which relations the entity stands with the others present in the enviroment (respectevily, _@ManytoMany, @OneToMany, @ManytoOne_). If we required of one or more values set not to be stored persistently, we ought to add the notation _@Transient_ to each and every of the concerned attributes.
As entities are also _classes_, methods of the class can also be specified, not only _setters_ and _getters_ for the attributes, but also for equality checks between instances of the same class.
Annotation @Table allows you to specify the details of the table that will be used to persist the entity in the database. Default values are provided for by _javax.persistence_ for each possible parameter of the specification.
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
