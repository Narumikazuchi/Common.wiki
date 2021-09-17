# Description
Defines a method to convert the implementing type to the type ```Type```.  
```csharp
public interface IConvertible<Type>
```

# Members
[ToType(System.IFormatProvider?)](#totypesystemiformatprovider)  

# Methods
## ToType(System.IFormatProvider?)
Converts this instance into a new instance of ```Type``` with the same value using the specified culture-specific formatting.  
```csharp
protected Type ToType(System.IFormatProvider?);
```