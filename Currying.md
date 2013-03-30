Currying transform a function that takes multiple arguments and returned it as a chain of functions

```kotlin
import org.funktionale.currying.*

val sum2ints = {(x: Int, y: Int)-> x + y }
val curried:(Int) -> (Int) -> Int = sum2ints.curried()
assertEquals(curried(2)(4), 6)
val add5 = curried(5)
assertEquals(add5(7), 12)
```