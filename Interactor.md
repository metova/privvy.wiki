#Interactor
The Interactor's purpose is to coordinate external dependencies. This can refer to actions such as fetching data from the database, requesting data from the network (or sat), or notifying the router to transition. There is minimal logic in this class, as it mostly serves as the middle man between the Presenter and the data, shielding the Presenter from any of the underlying implementation.

Interactors don't require much skeleton, so let's jump into an example (the extends and implements are, however, required):

```java
class NumberInteractor extends BaseInteractor implements NumberContract.Interactor {

    private FakeDb fakeDb;

    private NumberContract.Router router;

    NumberInteractor(NumberContract.Router router, FakeDb fakeDb) {
        this.router = router;
        this.fakeDb = fakeDb;
    }

    @Override
    public Observable<Number> getNumber() {
        return fakeDb.getNumber();
    }

    @Override
    public void incrementNumberBy(int value) {
        fakeDb.updateNumberBy(value);
    }

    @Override
    public Observable<Number> onNumberUpdated() {
        return fakeDb.numberUpdates();
    }

    @Override
    public void navigateToList() {
        router.navigateToList();
    }
}
```