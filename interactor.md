#Interactor
The Interactor's purpose is to coordinate external dependencies. This can refer to actions such as fetching data from the database, requesting data from the network (or sat), or notifying the router to transition. There is minimal logic in this class, as it mostly serves as the middle man between the Presenter and the data, shielding the Presenter from any of the underlying implementation.

```java
class SkeletonInteractor extends BaseInteractor implements SkeletonContract.Interactor {

    SkeletonInteractor() {
    }

}
```