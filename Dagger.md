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
}
```

The role of Dagger starts in the `ApplicationComponent`. It is instantiated in the `Application` subclass of your project, and it has the `@Singleton` scope. Provider methods in the Application module scoped with `@Singeleton` will return the same instance of that object throughout the Application lifecycle.

Note the method `HostComponent.Builder newHost();` This is crucial for setting up our `HostComponent` which we will talk about later. Along with a `HostComponent.Builder`, the ApplicationComponent provides external dependencies, such as a Database, API Service, etc that you may want to inject into your Privvy Interactors or other areas of your application.

___

## HostComponent ##

So now let's look at the aforementioned `HostComponent`...

```java
@HostScope
@Subcomponent(modules = {HostModule.class, /* optional */ YokeModule.class})
public interface HostComponent {

    PrivvyComponent newPrivvyComponent();

    @Subcomponent.Builder
    interface Builder {

        HostComponent.Builder hostModule(HostModule module);

        HostComponent build();
    }
}
```

The HostComponent is similar to the `ApplicationComponent` with a couple extra features. First off, instead of the `@Singleton` scope, you can see that it has a `@HostScope`. Any provides method in the `HostModule` or `YokeModule` annotated with `@HostScope` will return the same instance during the HostComponent's lifecycle.

Also note that it is a `@Subcomponent`, not just a `@Component`. This means that the `HostComponent` inherits all of the dependencies of it's parent (in this case `ApplicationComponent`).

Lastly, you'll see the `@Subcomponent.Builder` interface. This allows us to provide a custom Builder that can then be used to create our `HostComponent` instance. (Hint: Look back at our `ApplicationComponent` class and you'll see the method `HostComponent.Builder newHost();` which does exactly that.

Here's a small example of how a `HostComponent` might get created:

```java
public class MainActivity extends AppCompatActivity {

    public HostComponent hostComponent;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        hostComponent = SampleApplication.component.newHost()
                .hostModule(new HostModule(this))
                .build();

        setContentView(R.layout.main_activity);
    }
}
```

and its corresponding `HostModule`

```java
@Module
public class HostModule {

    private final AppCompatActivity activity;

    public HostModule(AppCompatActivity activity) {
        this.activity = activity;
    }

    @Provides
    @HostScope
    AppCompatActivity provideActivity() {
        return activity;
    }
}
```







