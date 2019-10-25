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
dovendo ora scegliere come implementare la relazione **Possesso** JPA mette a disposizione due tipi di alternative: Unidirezionale e Bidirezionale.

Facendo riferimento alle [Best Practices](https://docs.jboss.org/hibernate/core/3.3/reference/en/html/best-practices.html) di JPA sarebbe in ogni caso preferibile implementare Possesso come una relazione bidirezionale, anche se una discriminante effettiva dipende dai casi d'uso dell'applicativo.

Prendendo ad esempio lo schema di cui sopra, potrebbe essere interessante per la nostra applicazione venire a conoscenza semplicemente dei finanziamenti effettuati per ogni progetto.
In questo caso per Hibernate sarebbe conveniente utilizzare unicamente una relazione unidirezionale: in questo caso basterebbe infatti accedere a ProgettoEntity, senza effettuare ulteriori call sul database.
