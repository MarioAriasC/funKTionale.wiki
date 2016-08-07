```Either``` type is a common idiom on functional languages to manage errors. Either type is specially useful on multithreading applications.

```Either<L, R>``` represents a value of two posibilites, ```Left<L>``` or ```Right<R>``` but no both. Traditionally the ```Left<L>``` represent an error (Could be a ```java.lang.Exception```, a message, or any other type that is considered an error in your domain) and Right<R> a correct return. (Either could be used in other scenarios, but is considered unidiomatic)

Either type could be specially useful in Kotlin, 'cause at this version, Kotlin functions don't declare exceptions explicitly

This ```Either``` type is unbiased, it means that it doesn't favour any side. If you want a right-biased either type you could try ```org.funktionale.either.Disjunction```     


```kotlin
fun problematicFunction():String{
  //Exceptions could be raised here, but isn't showed explicitly in the function signature 
}

try{
  problematicFunction()
} catch(e:Exception){
  //do something boring with the exception
} 
 
```

With Either the return type show two possible returned values

```kotlin
fun problematicEitherFunction():Either<Exception, String>{
  /*If everything is ok, must be return Right(aString), if not the return must be Left(e).
    Remember that the Left side could be anything not just exceptions
  */
}

val v = problematicEitherFunction()
when(v){
  is Right<String> -> foo(v.right().get()) //do something with the return value
  is Left<Exception> -> {
     /*Do something boring with the exception. If you don't need the exception value
       you could use the mandatory else clause*/
  }
}

//or
if(v.isRight()){
  foo(v.right().get())
}else{
  //manage the error  
}

//or use the fold function
v.fold({e -> /*Manage the error*/}) {string -> 
  foo(string)
}

//or multi-assignment

val (e,string) = problematicEitherFunction()

if(string != null){

}

```

As managing errors is the most common use of Either, a ```eitherTry``` block is available to manage code that could raise exceptions into an ```Either``` value

```kotlin
val v:Either<Exception, String> = eitherTry{
  problematicFunction()
}
```