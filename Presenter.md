#Presenter
The Presenter contains the majority of business logic in the application in its attempt to decide how to "present" the data. If the Presenter needs any additional data or resource to complete its decision making, it calls upon the Interactor, to which it has a direct reference, in order to resolve such things. In essence, the Presenter assembles all the necessary pieces together, and puts them in a nice package for the View -- not caring in the slightest where the pieces are coming from. The disconnect between business model and ViewModel (more to come) is reconciled in the Presenter as well (and ONLY in the Presenter), via the Mapper (more to come). 

This is the minimum amount of code that goes into a Presenter:

```java
class SkeletonPresenter extends BasePresenter<SkeletonContract.View, SkeletonContract.Interactor> implements SkeletonContract.Presenter {

    //This can also be injected
    SkeletonMapper mapper;

    SkeletonPresenter(SkeletonContract.Interactor interactor) {
        super(interactor);
        mapper = new SkeletonMapper();
    }

    //This method comes from the BasePresenter abstract class. It gets implicitly called when the Presenter
    //calls setView(). Subscriptions are required to react to the Observables coming back from the Interactor
    @Override
    protected void setupSubscriptions() {
        //no op
    }
}
```

Because the skeleton doesn't give us much, here is an example Presenter from the Sample:

```java
class NumberPresenter extends BasePresenter<NumberContract.View, NumberContract.Interactor> implements NumberContract.Presenter {

    //Used to interact with other components
    private NumberUpdateYoke numberUpdateYoke;

    private NumberMapper mapper;

    NumberPresenter(NumberContract.Interactor interactor, NumberUpdateYoke numberUpdateYoke) {
        super(interactor);
        this.numberUpdateYoke = numberUpdateYoke;
        this.mapper = new NumberMapper();
    }

    @Override
    protected void setupSubscriptions() {
        //BasePresenter method
        addSubscriptions(
                //These are all "upstream" subscriptions, coming from events in the data layer, propagating upwards
                getInteractor().getNumber().subscribe(this::onNumberUpdated),
                getInteractor().onNumberUpdated().subscribe(this::onNumberUpdated),
                numberUpdateYoke.onNumberChanged().subscribe(getView()::updateFontSize)
        );
    }

    // The Contract method that responds to upstream events
    @Override
    public void onNumberUpdated(Number number) {
        Timber.d("Number updated to: %d", number.value);
        if (number.value > 10) {
            //Flowing back downstream, because we desire to route to a new View
            getInteractor().incrementNumberBy(-10);
            getInteractor().navigateToList();
        } else {
            getView().display(mapper.map(number));
        }
    }

    // The Contract method that responds to downstream events from the View
    @Override
    public void incrementNumberBy() {
        Timber.d("Incrementing number by 10");
        getInteractor().incrementNumberBy(10);
    }

}
```