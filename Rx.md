# The Role of Rx

Rx doesn't stand at the crux of the PRIVVY architecture as a whole, but is required in two different kinds of interactions: 1. The Interactor passing data to the Presenter, and 2. The communication between 1 Privvy component to another. 

## Interactor to Presenter

When the Presenter is instantiated, it adds all of its various subscriptions to the underlying Composite Subscription housed in its base class. These streams are built off of the Observables that the Interactor obtains from whatever outside dependency it talks to (as well as those from the next sub-header). This means that: 1. The Interactor always obtains its data in the form of an Observable, and 2. The Interactor never has a reference to the Presenter, seeing as it's only returning an Observable to whomever calls it.

## PRIVVY Component to PRIVVY Component

In order for a PRIVVY Component to notify another to do work, it needs reference to its PRIVVY Yoke. The Yoke is an abstracted PublishSubject (really a PublishRelay, which can't call onError or onSubscribe) that acts as a message queue between the Components. The sending Component calls onNext() on the Yoke whenever it desires communication, and the receiving Component subscribes to the Yoke in its addSubscriptions() method, and reacts accordingly. 