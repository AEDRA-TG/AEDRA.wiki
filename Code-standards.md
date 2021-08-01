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


* **Naming classes:** Camel case starting with upper case, the class name should start with a noun. Example: UniversityStudent.
* **Naming files:** All files created by the team must use camel case starting with upper case. Examples: StudentInput.txt, ChromeDriver.exe.
* **Naming packages:** Package names should start with com.prodigious.careers, and every package name uses this prefix followed by a dot (.) and the package name. Examples:
    * com.prodigious.careers.controllers 
    * com.prodigious.careers.model
    * com.prodigious.careers.tests
* **Commas:** After each comma, there should be a blank space. Example: myFunction(int a, String b, int c)
* **Comments:** 
    * Methods: Minimum required comments for each method Description, parameters, return. Do not comment getters, setters and default constructors. 
    * Classes: For classes document a brief description of the class purpose.
    * Inside code methods: Comment complex and multi-step methods, with brief one-line comments. Try to avoid block comments inside the code. 
* **Coding practices to avoid:**
    * Avoid using Thread.sleep.
    * Avoid using break statements in while loops.
    * Avoid using the “continue” keyword.
    * Avoid using if, while, etc without braces when there are one line blocks.