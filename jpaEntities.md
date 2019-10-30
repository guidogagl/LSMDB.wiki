# jpaEntities

The package _jpaEntities_ maps the actual tables handled by MySQL onto the Java code by exploiting Hibernate and _java.persistence_.
The entities in our sistem are:
- _AziendaEntity_, which corresponds to table _azienda_ in the database.
- _ProgettoEntity_, which corresponds to table _progetto_.
- _FinanziamentoEntity_, which corresponds to table _finanziamento_.
- _MessaggioEntity_, which corresponds to table _messaggio_.

The relationship among the entities are those highlitened in image (INSERIRE RIFERIMENTO IMMAGINE O RIPETERLA); however, not all the relationship are explicited in the code.
 - From _ProgettoEntity_ to _AziendaEntity_ the @ManyToOne relationship needs to be made explicit because when a new project is created, the name of the agency (which is _primary key_ for the scheme of _agenzia_) needs to be recalled. The relationship has not been made bidirectional because, whenever in our application it is needed to use information about the committent company, this  can be retrieved without actually operating on _azienda_: all the required data is already present in the _scheme_ of progetto. 
The fetching of these information is lazy, that is deferred to the moment of when the operation on _progetto_ is started, because of this unidirectionality.

- From _MessaggioEntity_ to _AziendaEntity_ the @ManyToOne relationship is made explicit because when a row in table _messaggio_ is created, both the sender and the receiver's identities (that is, the _nomeazienda_) need to be retrived, whereas when a row in _azienda_ is created, there is no need to retrieve information regarding the messages it has sent, whereas operazions _messaggio_-side, such as the updating of the table of messages on the user interface, requires the entity to know the sender and the receiver id. This also applies for the @ManyToOne relationship to _ProgettoEntity_: when a message is created, the id of the project is one of the fields of the scheme. However, there was no need to mark this relationship as bidirectional, because whenever it is needed to recall the sender and the receiver of the message, e.g. to update the message table in the user interface, all the required information is already present in the _messaggio_ scheme.
The fetching of _progetto-id_ is lazy, that is deferred to the moment of when the operation on _messaggio_ is started, because of this unidirectionality.
- From _FinanziamentoEntity_ to _AziendaEntity_ and to _ProgettoEntity_ the @ManyToOne relationship is explicit because an object related to _finanziamento_ will require both the knowlege of the company id and of the id of the projects, which are primary keys for the relative entities. However, the relationship from ProgettoEntity to FinanziamentoEntity is not marked as @OneToMany because when handling a finanziamento instance, the only information needed about, respectively, the financing agency and the project to which the stake are devolved are already present in _finanziamento_ and no actual reference to the corresponding elements in AziendaEntity and ProgettoEntity are needed.
The fetching of azienda_id and progetto_id is lazy, that is deferred to the moment of when the operation on _finanziamento_ is started, because of this unidirectionality.

When required, hash and equals methods have been overridden from the corresponding methods of class _Object_.