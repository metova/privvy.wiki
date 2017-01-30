# Yoke

Privvy Components don't always exist in a vacuum, however much we would like them to; communication between components is sometimes necessary. Say one wants to click a button of a Fragment, and have an adjacent Fragment's ListView be able to update its data or perform an animation: the first Fragment would have to push a notification to the second, if each Fragment's logic was perfectly self contained (as it should be). 

Enter: Yokes, which is a name referring to "the wooden crosspiece that harnesses two animals together". Yokes are simply wrappers for RxJava PublishSubjects. Yokes are injected into the Presenters of the communicating Privvy Components, and behave much like a message queue. In the above example, the Presenter of the ButtonFragment would call a wrapping method for the Yoke's onNext() method to which the Presenter of the ListView's Fragment would be subscribed, from its addSubscriptions() method.

Yokes are given a separate name because of how limited they're designed to be. Ideally, there should only be a single Yoke per Presenter-Presenter communication and not to be reused in other areas of the application -- as far away from a Event Bus implementation as possible. 

Sample:

```java
public class NumberUpdateYokeImpl implements NumberUpdateYoke {

    //This doesn't have to be a PublishSubject, but most of the time it will be
    //PublishRelay is a PublishSubject that can't call onError or onSuccess
    private PublishRelay<Integer> numberSubject = PublishRelay.create();

    public NumberUpdateYokeImpl() {
    }

    @Override
    public Observable<Integer> onNumberChanged() {
        return numberSubject.asObservable();
    }

    @Override
    public void changeNumber(int newNumber) {
        numberSubject.call(newNumber);
    }

}
```