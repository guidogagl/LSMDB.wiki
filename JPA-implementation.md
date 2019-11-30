![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureJPAMulti.png)

The software architecture-jpa shares with the software architecture-jdbc both the fact of being multi-client and the three-level structure (front-end, middleware and back-end) whose two out of three are identical (front end and middleware). What distinguishes them is the back-end level.
In this case, in fact, the back-end, although having the same task, is made up of the following packages:

- **JpAEntities** : is a software abstraction of the tables that make up the database, and as such each table involved is mapped onto a class
- **JPAConnect** : uses the structure provided by the JPAEntities package to interact with the database

!["dominating_sets_example2"](https://github.com/guidogagl/LSMDB/blob/master/img/UseCaseImages/switchButtons.PNG)
*Fig. 15: The picture represents how the switch buttons will appear*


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
