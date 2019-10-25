# JPA oneToMany tutorial

Supponiamo di avere due tabelle, Progetto e Finanziamento, in relazione tra loro 1 : N come evidenziato dal diagramma ER sottostante.

![ER diagram](https://github.com/guidogagl/LSMDB/blob/master/img/tutorial/ER.png)

La loro traduzione come JPA entities senza considerare la relazione sarebbe:
```
@Entity
@Table(name = "finanziamento", schema = "esercizio1", catalog = "")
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
@Table(name = "progetto", schema = "esercizio1", catalog = "")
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
