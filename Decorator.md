# Decorator

Seeing that the Views are dumb, and the Presenters don't have references to the layouts, complex or compound animations don't quite fall in. In the case that there needs to be animation logic, a Decorator class is required. A Presenter would have the reference to the Decorator, and pass the necessary information through to the View. In an attempt to teach through example, consider the following scenario:

1. Button in Fragment A is clicked
2. Fragment B animates upwards
3. Simultaneously, Fragment C animates downwards

The order of events would go as follows:

1. The Button click propagates down to its Presenter
2. The Presenter pushes this event onto its Yoke
3. The Presenters of Fragments B and C, subscribed to this Yoke, handle this event
4. When handling the event, the Decorators come up with the animation and pass back to the Presenters
5. The Presenters give this information to the Views
6. The Views animate

Although the programmatic flow of this is captured within Privvy, the exact implementation is not yet fleshed out. More on this is in future releases.