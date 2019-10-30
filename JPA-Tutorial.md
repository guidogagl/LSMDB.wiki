# JPA oneToMany tutorial

Supponiamo di avere due tabelle, Progetto e Finanziamento, in relazione tra loro 1 : N come evidenziato dal diagramma ER sottostante.

![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/tutorial/ER.png)

La loro traduzione come JPA entities senza considerare la relazione sarebbe:
```
@Entity
@Table(name = "finanziamento", schema = "mydb", catalog = "")
public class FinanziamentoEntity {
    private int id;
    private Integer budget;

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    public int getId() { return id;}
    public void setId(int id) { this.id = id;}

    @Basic
    @Column(name = "budget", nullable = true)
    public Integer getBudget() { return budget;}
    public void setBudget(Integer budget) { this.budget = budget; }
}
```
```
@Entity
@Table(name = "progetto", schema = "mydb", catalog = "")
public class ProgettoEntity {
    private int id;
    private String nome;
    private String descrizione;
    private Integer budget;

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false)
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    @Basic
    @Column(name = "nome", nullable = true, length = 500)
    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }

    @Basic
    @Column(name = "budget", nullable = true)
    public Integer getBudget() { return budget; }
    public void setBudget(Integer budget) { this.budget = budget; }

    @Basic
    @Column(name = "descrizione", nullable = true, length = 500)
    public String getDescrizione() { return descrizione; }
    public void setDescrizione(String descrizione) { this.descrizione = descrizione; }
}
```
dovendo ora scegliere come implementare la relazione **Possesso**, JPA mette a disposizione due tipi di alternative: Unidirezionale e Bidirezionale.

## Annotations

Facendo riferimento alle [Best Practices](https://docs.jboss.org/hibernate/core/3.3/reference/en/html/best-practices.html) di JPA sarebbe in ogni caso preferibile implementare Possesso come una relazione bidirezionale, anche se una discriminante effettiva dipende dai casi d'uso dell'applicativo.

Se nei casi d'uso non ci fosse bisogno di tenere effettivamente collegate le due entità, oppure di tenerle collegate soltanto in una direzione, potrebbe essere conveniente sfruttare una relazione unidirezionale.

Nella fattispecie, avendo bisogno di sapere quale progetto sia collegato ad ogni finanziamento è necessario usare l'annotation @ManyToOne
```
public class FinanziamentoEntity {
    ...
    private ProgettoEntity progetto;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "progetto_id", nullable = false)
    public ProgettoEntity getProgetto(){ return this.progetto ;};
    public void setProgetto(ProgettoEntity _progetto){ this.progetto = _progetto; };
    ...
}
```
in questo modo sarà possibile creare una colonna, nella tabella finanziamento, "finanziamento_id" che contiene la chiave dell'entità Progetto, attraverso l'annotation @JoinColumn. 
Per ottenere questo è necessario inserire un oggetto di tipo ProgettoEntity nella classe FinanziamentoEntity che viene istanziato ogni volta che è creato un progetto.

Nel caso in cui avessimo bisogno di mantenere in memoria tutti i finanziamenti posseduti da un singolo progetto, per potervi accedere attraverso l'entità ProgettoEntity invece occorre usare l'annotation @OneToMany
```
public class ProgettoEntity {
    ...
    private List<FinanziamentoEntity> myFinances;

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY, mappedBy = "progetto")
    public List<FinanziamentoEntity> getMyStakes(){ return this.myStakes ;};
    public void setMyStakes(List<FinanziamentoEntity> _stakes){ this.myStakes = _stakes; };
    ...
}
```
In questo modo l'entità ProgettoEntity contiene al suo interno una lista di finanziamenti ( volendo istanziabili anche come "Set" ) che rappresenta tutti i finanziamenti posseduti da lui. Gli oggetti FinanziamentoEntity appartenenti alla lista sono inoltre mappati attraverso la proprietà "mappedBy" dall'attributo progetto ( ProgettoEntity ) presente in FinanziamentoEntity, creando in questo modo una relazione bidirezionale. 


Prendendo ad esempio lo schema di cui sopra, potrebbe essere interessante per la nostra applicazione venire a conoscenza semplicemente dei finanziamenti effettuati per ogni progetto.
In questo caso per Hibernate sarebbe conveniente utilizzare unicamente una relazione unidirezionale: in questo caso basterebbe infatti accedere a ProgettoEntity, senza effettuare ulteriori call sul database.

![JPA Tutorial](https://github.com/guidogagl/LSMDB/blob/master/JPA_Tutorial.pdf)
[Project Presentation](https://github.com/guidogagl/LSMDB/blob/master/JPA_Tutorial.pdf "Project Presentation PDF")