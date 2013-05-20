Although Kotlin have an excelent support for dealing with nulls (Nullables types, Smart casts), some functionals styles use an ```Option``` type

```kotlin
//Without Option
val nullableString:String? = foo()
val aString = if(nullableString != null){
  nullableString 
} else{
  "Default String"
}

//With Option
val optionString:Option<String> = foo().toOption() //toOption() is an extension function

//using when
val aString = when(optionString){
  is Some<String> -> optionString.get()
  else -> "Default String"
}

//using isEmpty
val aString = if(optionString.isEmpty()){
  optionString.get()
} else {
  "Default String"
}

//using fold(ifEmpty, f), 
val aString = optionString.fold({ "Default String" }){ it }

//using getOrElse
val aString = optionString.getOrElse{ "Default String" } 
``` 