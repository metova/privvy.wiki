# AutoValue

Reading the [ViewModels](https://github.com/metova/privvy/wiki/viewmodel) page provides the background as to why AutoValue is necessary. 

AutoValue is a Google library in its Auto project that was designed just for this purpose. Reference documentation can be seen here: [Google's AutoValue](https://github.com/google/auto/blob/master/value/userguide/index.md). Essentially, AutoValue objects are abstract classes that do all the boilerplate stuff needed in value classes for you. Once created, one interacts with them in the same exact way as a regular model, so portability is fine. The creation of the AutoValue models happens within the Mapper classes, so no class outside of these two should can even recognize this different implementation.