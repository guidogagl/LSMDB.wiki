## jpaConnect
JpaConnect is a package containing three classes (_DepositoDati_, _FundracingManager_, FundracingEntityManager_) which act as intermediaries between package _application_ and package _jpaEntities_.
Class _DepositoDati_ operates closest to the front-end layer and shields from class Fundracing the other two classes, as _Fundracing_ will only use instances of _FundracingManager_ (and through a deference mechanism, of _FundracingEntityManager_) through _DepositoDati_. On the other hand, _DepositoDati_ relies on a reference to _FundracingManager_, a private attribute of its, to interact with FundracingEntityManager, which operates closest to jpaEntities and thus the bottom part of the backend layer.

IMMAGINE (to be completed)

# DepositoDati

Class DepositoDati inherits some characteristics from the Task0 implementation of the same class, which for further reference can be found in the _SQLConnect_ package; it handles methods that allow the user to:
-	retrieve information 
