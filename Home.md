#Sliver: The New Refclient UI Architecture#

##Overview
Sliver is based off of a popular iOS architecture called VIPER, an acronym for "View Interactor Presenter [E] Router", which in turn was based off of the much more platform agnostic MVP architecture. While REFCLIENT doesn't need to address the same problems as iOS, the separation of responsibility that VIPER (Sliver) provides holds true regardless of platform. <br><br>
With Sliver, we can migrate all of our business logic out of our views and unit test it as intended, instead of mixing together our instrumentation and unit tests trying to accommodate monstrous view classes. We can also delegate the acquisition of external dependencies, so that this does not pollute our newly isolated business logic. Finally, we can maintain a single source of truth from the data we acquire, such that our application never enters unpredictable, untestable states. There are 6 types of classes to help us achieve this, organized and grouped into their own subcomponents - one of each class in a subcomponent:
- View
- Presenter
- Interactor
- Router
- ViewModel
- Mapper

It looks like this (sans the Mapper and ViewModel, which are critical, but behave more like utilities):

<img src="https://github.com/jackmalpo/Sliver/blob/master/ArchitectureDiagram.png" alt="Architecture" align='center'>


##View
This is either an Activity or Fragment. These are dumb classes whose only purpose is to hold the references to the widgets from the XML. It simply receives UI events, such as a click, and passes it off for it to be handled elsewhere (its presenter). There is minimal to no logic in the entire class due to this delegation of responsibility. In addition to the references to the widgets, the View needs a reference to its Presenter, which it gets from the Host component (more on Dagger to come).

##Presenter
Whereas the View takes care of the "what", the Presenter is in charge of the "how". //todo:finish

##Interactor
The Interactor's purpose is to coordinate external dependencies. This can refer to actions such as fetching data from the database, requesting data from the network (or sat), or notifying a router to transition. There is minimal logic in this class, as it mostly serves as the middle man between the Presenter and the data, shielding the Presenter from any of the underlying implementation.

##Router
Router's are fairly self-evident: they route to an external Host Component (Activity), or transition Fragments. If a view on the screen needs to change, the Interactor communicates this to the Router, and the Router makes it happen.

##ViewModel
//todo

##Mapper
//todo

##The role of Dagger
//todo

##The role of Rx
//todo

##Testing
//todo

