#Presenter
Whereas the View takes care of the "what", the Presenter is in charge of the "how". The Presenter contains the majority of business logic in the application in its attempt to decide how to "present" the data. If the Presenter needs any additional data or resource to complete its decision making, it calls upon the Interactor, to which it has a direct reference, in order to resolve such things. In essence, the Presenter assembles all the necessary pieces together, and puts them in a nice package for the View -- not caring in the slightest where the pieces are coming from. The disconnect between business model and ViewModel (more to come) is reconciled in the Presenter as well (and ONLY in the Presenter), via the Mapper (more to come). 

This is the minimal amount of code that goes into a Presenter:

```java
class SkeletonPresenter extends BasePresenter<SkeletonContract.View, SkeletonContract.Interactor> implements SkeletonContract.Presenter {

    SkeletonMapper mapper;

    SkeletonPresenter(SkeletonContract.Interactor interactor) {
        super(interactor);
        mapper = new SkeletonMapper();
    }

    //This method comes from the BasePresenter abstract class. It gets implicitly called when the Presenter
    //calls setView(). Subscriptions are required to react to the Observables coming back from the Interactor
    @Override
    protected void setupSubscriptions() {
        /*
        addSubscriptions(
                getInteractor().getNumber().subscribe(this::displayNumber)
        );
        */
    }

    //Other methods denoted in the SkeletonContract.Presenter would go here
    //For example:
    /* @Override
    public void displayNumber(Number number) {
        getView().displayNumber(mapper.map(number));
    } */
}
```