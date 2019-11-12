## Database Implementation (Key-Value)
### Feasibility Study 

We have conducted a feasibility study to decide if it was appropriate to implement, at least partially, our database though key value.

Feasibility Study Presentazione


### Key-Value Bucket

AziendaEntity:Volkswagen:indirizzo=Viale G.R. Gumpert 1, Verona
AziendaEntity:Volkswagen:password=Volkswagen
AziendaEntity:Volkswagen:urlLogo=https://www.stickpng.com/assets/images/580b585b2edbce24c47b2cf2.png

AziendaEntity:Volkswagen:urlSito=https://www.volkswagen.it/it.html

//others

MessaggioEntity:3:testo=Vorremmo un finanziamento per pubblicizzare la nuova auto

//others

ProgettoEntity:1:descrizione=Sono Elon Musk, e mi servono soldi per andare sulla luna
ProgettoEntity:1:nome=Viaggio-Luna
ProgettoEntity:1:budget=6000000
ProgettoEntity:1:azienda=Tesla
ProgettoEntity:1:Progress=100.0
ProgettoEntity:1:Stake=6000000


### Software Architecture-KeyValue

![SoftwareArchitectureDiagram](https://github.com/guidogagl/LSMDB/blob/master/img/softwareArchitectureKVMulti.png)


The software architecture, based on the JPA software architecture, fully shares the division into levels and the packages that make up each level. What distinguishes the two architectures is the additional package that makes up the layer
backend package, namely the lvDBConnect package, which manages the KeyValueDataBase.
The classes that make up this package are:

- **Connect** : opens the connection with the levelDBStore and provides the operations to interact with it
- **DepositoDatiLevelDb** : extension of the class DepositoDati present in the JPAConnect, in addition to being able to use its functionality, it offers additional functions that allow the higher level to obtain and write information on the cache
