Validation is useful to get a global overview when you have several Disjunction values.  

One can combine several results without stopping at the first error :
```kotlin
 
 import org.funktionale.either.Disjunction.*

 val e1 = Disjunction.right(1)
 val e2 = Disjunction.left("Not a number")
 val e3 = Disjunction.right(3)
 val e4 = Disjunction.left("Division by zero")
 
 val validation = Validation(e1, e2, e3, e4)
 validation.hasFailures // true
 validation.failures // listOf("Not a number", "Division by zero")
```
