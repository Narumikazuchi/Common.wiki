<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Converts types that implement the ```IConvertible<TType>``` interface.  
```csharp
public static class Converter
```

# Members
[ToType&lt;TConvertible, TType&gt;(TConvertible)](#totypetconvertible-ttypetconvertible)  
[ToType&lt;TConvertible, TType&gt;(TConvertible, System.IFormatProvider)](#totypetconvertible-ttypetconvertible-systemiformatprovider)  

# Methods
## ToType&lt;TConvertible, TType&gt;(TConvertible)
Converts the specified ```TConvertible``` into the ```TType``` type.  
```csharp
TType ToType<TConvertible, TType>(TConvertible) 
    where TConvertible : IConvertible<TType>;
```

## ToType&lt;TConvertible, TType&gt;(TConvertible, System.IFormatProvider)
Converts the specified ```TConvertible``` into the ```TType``` type using the specified culture-specific formatting.  
```csharp
TType ToType<TConvertible, TType>(TConvertible, 
                                  System.IFormatProvider) 
    where TConvertible : IConvertible<TType>;
```  

#### See also
[IConvertible](https://github.com/Narumikazuchi/Common/wiki/IConvertible)