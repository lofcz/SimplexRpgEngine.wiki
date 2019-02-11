<p align="center">
  <img src="http://stagl.cz/imageHosting/simplex/code.png"/>
</p>

Welcome to the Code Guideline section of the Manual. This is one-page document explaining basic code rules when using Simplex Engine. Consult this document at any time thoroughly. 

## Brackets
_The only way brackets should be used. Both brackets are on a new line, code inside a block is offseted by one tab, which is set to 4 spaces._
```csharp
if (something) 
{
    // 1 tab (4 spaces)
}

```

## Variables
_Variables are always names using camel case, starting with a small letter._
```csharp
int myVariable = 1;
Vector2 myVector = Vector2.Zero;
```

## Attributes
_Always name attributes using camel case, staring with a capital letter._
```csharp
int MyAttribute {get; set;}
```

## Internal variables
_Always prefix internal variables with underscore, continue camel case starting with a small letter_
```csharp
private int _myInternal;
public int MyPublic 
{
    get 
    {
         return _myInternal;
    }
    
    set
    {
         _myInternal = value;
    }
}
```
## Methods
_Always name methods with camel case, starting with a capital letter. Always insert a space after a comma in a method call / definition._
```csharp
public int Sum(int a, int b)
{
     return a + b;
}
```

## Interfaces
_Always prefix an interface with I, following with camel case with a capital first letter._
```csharp
interface ISomething
{
     int a;
     int b;
}
```

## SGML Commands
_Always use snake case for naming sgml commands, preserve namespaces in naming._
```csharp
public int library_sum(int a, int b)
{
     return a + b; 
}
```

## Classes
_Always name your properties with a camel case, starting with a capital letter_
```csharp
public class MyClass
{

}
```

## Properties
_Always name your properties with a camel case, starting with a capital letter_
```csharp
public class MyClass
{
     public int PropertyA;
     public int PropertyB;
}
```





