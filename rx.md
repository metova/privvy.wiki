# The Role of Rx

Rx doesn't stand at the crux of the PRIVVY architecture as a whole, but is required in two different kinds of interactions: 1. The Interactor passing data to the Presenter, and 2. The communication between 1 Privvy component to another. 

## Interactor to Presenter

When the Presenter is instantiated, it adds all of its various subscriptions to the 