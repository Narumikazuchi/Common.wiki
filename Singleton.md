<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Provides derived classes with a way to force the singleton pattern.  
```csharp
public abstract class Singleton
```

# Members
## Defined
[Singleton()](#singleton)  

# Constructors
## Singleton()
Initializes the ```Singleton```.  
```csharp
protected Singleton();
```

# Access
Objects that inherit from the ```Singleton``` abstract class can only be accessed by the ```Singleton<TClass>``` static class. Singletons cannot have a public constructor, cannot be instantiated through reflection and are required to have a parameterless non-public constructor.  
```csharp
public static class Singleton<TClass> 
    where TClass : Singleton
```

## Access through a property
Gets the singleton instance for the ```TClass``` class.  
```csharp
TClass Instance { get; }
```  
Example:  
```csharp
public class FooBar : Singleton
{
    private FooBar() 
    { }
    ...
}
...
public void DoSomething()
{
    FooBar foo = Singleton<FooBar>.Instance;
    ...
}
```  