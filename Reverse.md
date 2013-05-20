The ```reverse()``` function (flip in other languages) return the same function with his parameters in reversed order

```kotlin
val f = {(s:String, i:Int, l:List<Long>) -> /* */}

val r:(List<Long>,Int,String) -> Unit = f.reverse()
``` 