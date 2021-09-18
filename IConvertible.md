<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Defines a method to convert the implementing type to the type ```TType```.  
```csharp
public interface IConvertible<TType>
```

# Members
## Defined
[ToType(System.IFormatProvider?)](#totypesystemiformatprovider)  

# Methods
## ToType(System.IFormatProvider?)
Converts this instance into a new instance of ```TType``` with the same value using the specified culture-specific formatting.  
```csharp
protected TType ToType(System.IFormatProvider?);
```  

#### See also
[Converter](https://github.com/Narumikazuchi/Common/wiki/Converter)