# jpaEntities

![jpaEntities](https://github.com/guidogagl/LSMDB/blob/master/img/jpaEntities.jpg)

In the perspective of rearranging the data management mechanism of the relational database underneath the application layer, it has been chosen to implement a package _jpaEntities_, exploiting one of the nodal feautures of JPA, that is the concept of _entity_.
An _entity_ is a Java object which may correspond to one or more Java tables. The attributes of each scheme are usually transposed to  attributes of the class, with added notation to specify their role database-wise (e.g. wheter they were a primary key (@Id) or just a plain one (@Basic). It is also possible to note characteristcs about their relative columns in the database (@Columns) and in which relations the entity stands with the others present in the enviroment (respectevily, @ManytoMany, @OneToMany, @ManytoOne etcetera).
As entities are also _classes_, methods of the class can also be specified, not only _setters_ and _getters_ for the attributes, but also for equality checks between instances of the same class.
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


