The ```reverse()``` function (named "flip" in other languages) returns the same function with its parameters in reverse order

```kotlin
val f = {(s:String, i:Int, l:List<Long>) -> /* */}

val r:(List<Long>,Int,String) -> Unit = f.reverse()
``` 