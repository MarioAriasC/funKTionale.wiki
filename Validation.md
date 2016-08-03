Validation is useful to get a global overview when you have several Either values.
You can combine several results in a validation (without stopping at the first error) :

```scala
 val e1: Either<String, Int> = Either.Right(1)
 val e2: Either<String, Int> = Either.Left("Not a number")
 val e3: Either<String, Int> = Either.Right(3)
 val e2: Either<String, Int> = Either.Left("Division by zero")
 
 val validation = Validation(e1, e2, e3)
 validation.hasFailures //true
 validation.failures // listOf("Not a number", "Division by zero")
```