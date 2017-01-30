# The Role of Dagger

Privvy relies heavily on Dagger in order to create the various Privvy components. Let's walk through the implementation details of this setup so you can see how to get up and running with a new Privvy component.

***Note*** - It is highly recommended that you read and understand Dagger [Subcomponents and Scopes] (https://google.github.io/dagger/subcomponents.html) before reading further to avoid confusion.

___

## ApplicationComponent ##

```java
@Singleton
@Component(modules = {ApplicationModule.class})
public interface ApplicationComponent {

    HostComponent.Builder newHost();

    FakeDb fakeDb();
}
```

The role of Dagger starts in the `ApplicationComponent`. 
