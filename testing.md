# Testing

One of the key reasons why a UI architecture like this is so useful is due to the ease of testing. Most of the tests will be able to be pure JUnit tests, and Espresso tests can remain more "black-box" tests with no knowledge of the underlying architecture.

## Unit Tests ##

Here's an example of a unit test for a sample Interactor implementation:

```java
public class ButtonInteractorTest {

    @Mock
    FakeDb fakeDb;

    private ButtonInteractor buttonInteractor;

    @Before
    public void setup() {
        MockitoAnnotations.initMocks(this);
        buttonInteractor = new ButtonInteractor(fakeDb);
    }

    @Test
    public void incrementNumberBy_updatesFakeDbNumber() {
        buttonInteractor.incrementNumberBy(1);
        verify(fakeDb).updateNumberBy(1);
    }
}
```

This is a very simple unit test, but if done correctly, most of your Privvy implementation unit tests should be able to be as clean and simple as this. External dependencies can be mocked and each method can be tested with all of the possible edge cases accounted for.