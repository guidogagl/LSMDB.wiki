# jpaEntities

![jpaEntities](https://github.com/guidogagl/LSMDB/blob/master/img/jpaEntities.jpg)

In the perspective of rearranging the data management mechanism of the relational database underneath the application layer, it has been chosen to implement a package _jpaEntities_, which represents the table in the database. Package _jpa.persistence_ is employed as to guarantee a persistent way the data stored in the database.

Each table is represented by an _entity_, that is, quoting the official Oracle documentation, "object whose nontransient fields should be persisted to a relational database".
All the entities are managed in the overlaying layer by instances of the classes of the _jpaConnect_ package.
The framework _Hibernate_ is used as to guarantee persistency, as it allows the representation of database objects inside a Java applicative.
INSERIRE SCHEMA

** 1)AgenziaEntity **

Class AgenziaEntity represents the table _Agenzia_ in the database. From its private attributes:

```
private String nomeAzienda;
private String urlLogo;
private String urlSito;
private String indirizzo;
private Integer cap;
private String password;
```
its scheme is defined in this way:
