...

### Arrange-Act-Assert

The AAA (Arrange-Act-Assert) pattern has become almost a standard across the industry. It suggests that you should divide your test method into three sections: arrange, act and assert. Each one of them only responsible for the part in which they are named after.

Following this pattern does make the code quite well structured and easy to understand. In general lines, it would look like this:

```cs
// arrange
var repository = Substitute.For<IClientRepository>();
var client = new Client(repository);

// act
client.Save();

// assert
mock.Received.SomeMethod();
```
> Comments `//` can be skipped.

### Gherkin Syntax

Gherkin Syntax explains behavior using the GivenWhenThen approach.

This approach aligns with the pattern used to structure the unit test, via AAA.

Format:

- **Given**: _Given a certain setup or precondition exists for the test._
- **When**: _When an action is performed._
- **Then**: _Then the indicated result is expected._

...



