Validation is useful to get a global overview when you have several Either values.  

One can combine several results without stopping at the first error :
```scala
 val e1: Either<String, Int> = Either.Right(1)
 val e2: Either<String, Int> = Either.Left("Not a number")
 val e3: Either<String, Int> = Either.Right(3)
 val e4: Either<String, Int> = Either.Left("Division by zero")
 
 val validation = Validation(e1, e2, e3, e4)
 validation.hasFailures //true
 validation.failures // listOf("Not a number", "Division by zero")
```