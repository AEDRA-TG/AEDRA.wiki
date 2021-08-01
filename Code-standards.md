# Code Standards

This document is the C# coding standard that will be applied to develop AEDRA project.

### Indentation
One tab (4 spaces)

### Braces placement
The opening brace ( { ) should be placed at the end of the line immediately preceding the block of code it contains. Example: 

> Braces placement
>```csharp
>public void function(){
>
>}
>```

>Conditional braces placement
>```csharp
>if ( condition ) {
>    return true;
>} else {
>    return false;
>}
>```

### Wrapping lines
When doing line breaks separate by comma or by points accordingly, the new lines should be aligned 1 tab space to the right.

> Line break (Points)
>```csharp 
>myMethodInvocation( myParemeter, mySecondParameter)
>    .findBy( myValue )
>    .sort();
>```

> Line break (Commas)
>```csharp 
>myClassConstructor( thisIsAlongParameter, thisIsAlongParameter,
>    thisIsAlongParameter, thisIsAlongParameter);
>```

### Naming conventions

* **Constants:** upper case letters, with an underscore for many words. Examples: PI, EARTH_RADIUS 
* **Variable names:** Camel case starting with lower case, avoid abbreviations. All variable names must be self-explanatory


| Valid variable names | Invalid variable names |
| ------------- | ------------- |
| peopleNumber  | PeopleNumber  |
| librariesAmount  | cantLib  |
| usersEmail| uSeRsEmAiL  |

* **Method names:** Camel case starting with lower case, always start methods with a verb and avoid abbreviations. All method names must be self-explanatory.

| Valid method names | Invalid method names |
| ------------- | ------------- |
| getAge() | age() |
| calculateDistance() | calcDist() |
| findUser() | FindUser() |