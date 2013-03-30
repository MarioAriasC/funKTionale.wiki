We use partial application when we want to "fix" some parameters of a given function, resulting in new functions

```kotlin
import org.funktionale.partials.*
//use explicit typing for clarity sake
val prefixAndPostfix: (String, String, String) -> String = {(prefix:String, x:String,postfix:String) -> "${prefix}${x}${postfix}"}  

val prefixAndBang: (String, String) -> String = prefixAndPostfix.partially3("!")

val hello: (String) -> String = prefixAndBang.partially1("Hello, ")

assertEquals(hello("funKTionale"),"Hello, funKTionale!")

```