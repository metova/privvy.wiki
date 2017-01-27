#Sliver: The New Refclient UI Architecture#

##Overview
Sliver is based off of a popular iOS architecture called VIPER, an acronym for "View Interactor Presenter Entity Router", which in turn was based off of the much more platform agnostic MVP architecture. While REFCLIENT doesn't need to address the same problems as iOS, the separation of responsibility that VIPER (Sliver) provides holds true regardless of platform. <br><br>
With Sliver, we can migrate all of our business logic out of our views and unit test it as intended, instead of mixing together our instrumentation and unit tests trying to accommodate monstrous view classes. We can also delegate the acquisition of external dependencies, so that this does not pollute our newly isolated business logic. Finally, we can maintain a single source of truth from the data we acquire, such that our application never enters unpredictable, untestable states. There are 6 types of classes to help us achieve this, organized and grouped into their own subcomponents - one of each class in a subcomponent:
- View
- Presenter
- Interactor
- Router
- ViewModel
- Mapper

It looks like this (sans the Mapper and ViewModel, which are critical, but behave more like utilities):

<img src="https://github.com/jackmalpo/Sliver/blob/master/ArchitectureDiagram.png" alt="Architecture" align='center'>

##Interactor
The Interactor's purpose is to coordinate external dependencies. This can refer to actions such as fetching data from the database, requesting data from the network (or sat), or notifying the router to transition. There is minimal logic in this class, as it mostly serves as the middle man between the Presenter and the data, shielding the Presenter from any of the underlying implementation.

##Router
Routers are fairly self-evident: they route to an external Host Component (Activity), or they transition Fragments. If a view on the screen needs to change, the Interactor communicates this to the Router, and the Router makes it happen.

##ViewModel
A ViewModel is an immutable chunk of data that populates the View. It only contains the exact fields necessary to allow the View to be completed, therefore, a ViewModel is specific to the View around which it is designed. Its immutability is to prevent any discordance with the "single source of truth" that is the data source. This is critical in preventing unpredictable states in the application. To emphasize the importance of immutability, ViewModels in Sliver are AutoValue classes (more to come), which for all intents and purposes cannot be changed.

##Mapper
Mappers are single responsibility units which convert a specific database model to a specific ViewModel. They are employed by the Presenter of the same Sliver Component. Mappers should be used in the Rx stream between a Presenter and an Interactor.

## The Principle of Data Immutability
//todo

##The Role of Dagger
//todo

##The Role of Rx
//todo

##AutoValue
//todo

##Testing
//todo

##Package Structure
//todo

##Various Musts
//todo

##Notes
//todo
