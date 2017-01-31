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

Note the method `HostComponent.Builder newHost();` This is crucial for setting up our `HostComponent` which we will talk about later. Along with a `HostComponent.Builder`, the ApplicationComponent provides external dependencies, such as a data store, API service, etc that you may want to inject into your Privvy Interactors or other areas of your application.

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

The HostComponent is similar to the `ApplicationComponent` with a couple extra features (ignore `PrivvyComponent newPrivvyComponent();` for now, we'll come back to that later). First off, instead of the `@Singleton` scope, you can see that it has a `@HostScope`. Any provides method in the `HostModule` or `YokeModule` annotated with `@HostScope` will return the same instance during the HostComponent's lifecycle.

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

As you can see, to create our new `HostComponent` and assign `MainActivity` as the Host of our Privvy subcomponents, we first get a reference to our `ApplicationComponent` and call `newHost` which returns us our `HostComponent.Builder` we just talked about. Then we create a new HostModule and pass `this` as the Host, and build our `HostComponent`. We can now inject MainActivity as the Host to future Privvy subcomponents.

***Note*** - Take a look at the `HostModule` implementation to see how we provide the Activity to other subcomponents. The `YokeModule` houses Yoke implementations that communicate between Privvy Presenters within a Host.

___
##PrivvyComponent##

The next component in the series of `Subcomponents` you'll come across is the `PrivvyComponent`. This component is in charge of housing all of the various Privvy subcomponents that will be created throughout the application.

The `PrivvyComponent` is a subcomponent of the `HostComponent`, so it can receive dependencies from itself, as well as the `HostComponent` and `ApplicationComponent`.

Here's what the component looks like:

```java
@PrivvyScope
@Subcomponent(modules = PrivvyModule.class)
public interface PrivvyComponent {

    void inject(ButtonFragment fragment);

    void inject(NumberFragment fragment);
}
```

The component itself is extremely simple. It simply holds `inject` methods used to support field injection into your Fragments or Activities.

Likewise, the `PrivvyModule` is also quite simple:

```java
@Module(subcomponents = {
        NumberComponent.class,
        ButtonComponent.class,
})
public class PrivvyModule {

    @Provides
    @PrivvyScope
    NumberComponent provideNumberComponent(NumberComponent.Builder builder) {
        return builder.numberModule(new NumberModule()).build();
    }

    @Provides
    @PrivvyScope
    ButtonComponent provideButtonComponent(ButtonComponent.Builder builder) {
        return builder.buttonModule(new ButtonModule()).build();
    }
}
```

It simply provides Privvy subcomponents by taking in a Component.Builder (which Dagger will automatically provide for us since we listed those subcomponents in the @Module annotation at the top of the class), and returns a built instance of that component.

Here's how we can build a new PrivvyComponent and inject an example Privvy subcomponent into a Fragment:

```java
public class ButtonFragment extends Fragment implements ButtonContract.View {

    @Inject
    ButtonComponent buttonComponent;
    
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        ((MainActivity) getActivity()).hostComponent.newPrivvyComponent().inject(this);
    }
}
```

Just like when we built our new `HostComponent` and had to get a reference to its parent, the `ApplicationComponent`, we now have to get a reference to that `HostComponent` to build a new `PrivvyComponent`. Once we have that, we can then inject any of the dependencies provided in the `PrivvyModule`

___

## Individual Privvy Implementations ##

Last, but not least, we have the individual Privvy implementations, each of which get their own component to build their dependency graph. Let's take this sample `ButtonComponent` that was injected into our `ButtonFragment` from the last section to use as an example:

```java
@ButtonScope
@Subcomponent(modules = {ButtonModule.class})
public interface ButtonComponent {

    ButtonContract.Presenter presenter();

    @Subcomponent.Builder
    interface Builder {

        Builder buttonModule(ButtonModule module);

        ButtonComponent build();
    }
}
```

This looks quite a bit like `HostComponent` `Subcomponent` we talked about earlier. It has its own `@ButtonScope`, has its own `Subcomponent.Builder`, and has a method `presenter()` which Dagger will implement to provide us an instance of a `ButtonContract.Presenter` that we define in our `ButtonModule` like so: 

```java
@Module
public final class ButtonModule {

    @Provides
    @ButtonScope
    ButtonContract.Presenter providePresenter(ButtonContract.Interactor interactor, NumberUpdateYoke numberUpdateYoke) {
        return new ButtonPresenter(interactor, numberUpdateYoke);
    }

    @Provides
    @ButtonScope
    ButtonContract.Interactor provideInteractor(FakeDb fakeDb) {
        return new ButtonInteractor(fakeDb);
    }

    @Provides
    @ButtonScope
    ButtonContract.Router provideButtonRouter(AppCompatActivity activity) {
        return new ButtonRouter(activity);
    }

}
```

The ButtonModule provides all of the individual pieces of the Privvy implementation (besides the `View`) and pulls in necessary external dependencies (notice how it relies on dependencies both from the `HostComponent` and `ApplicationComponent`. Provide methods in these modules should return have the Contract interface as their return type and return an implementation of that interface. This will aid when we get into testing as it greatly reduces coupling to specific implementations.






