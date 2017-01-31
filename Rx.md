# The Role of Rx

Rx doesn't stand at the crux of the Privvy architecture as a whole, but is required in two different kinds of interactions: 1. The Interactor passing data to the Presenter, and 2. The communication between Privvy components. 

## Interactor to Presenter

When the Presenter is instantiated, it adds all of its various subscriptions to the underlying Composite Subscription housed in its base class. These streams are built off of the Observables that the Interactor obtains from whatever outside dependency it talks to (as well as those from the next sub-header). This means that: 1. The Interactor always obtains its data in the form of an Observable, and 2. The Interactor never has a reference to the Presenter, seeing as it's only returning an Observable to whomever calls it.

## Privvy Component to Privvy Component

This is mostly covered in the [Yoke](https://github.com/metova/privvy/wiki/yoke) section. Presenters call what is essentially a PublishSubject's onNext whenever it needs to push data, while others subscribe to the Yoke at instantiation.
