<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Converts types that implement the ```IConvertible<TResult>``` interface.  
```csharp
public static class Converter
```

# Members
[ToType&lt;TConvertible, TResult&gt;(TConvertible)](#totypetconvertible-tresulttconvertible)  
[ToType&lt;TConvertible, TResult&gt;(TConvertible, System.IFormatProvider)](#totypetconvertible-tresulttconvertible-systemiformatprovider)  

# Methods
## ToType&lt;TConvertible, TResult&gt;(TConvertible)
Converts the specified ```TConvertible``` into the ```TResult``` type.  
```csharp
public static TType ToType<TConvertible, TResult>(TConvertible) 
    where TConvertible : IConvertible<TResult>;
```

## ToType&lt;TConvertible, TResult&gt;(TConvertible, System.IFormatProvider)
Converts the specified ```TConvertible``` into the ```TResult``` type using the specified culture-specific formatting.  
```csharp
public static TType ToType<TConvertible, TResult>(TConvertible, 
                                                  System.IFormatProvider) 
    where TConvertible : IConvertible<TResult>;
```  

#### See also
[IConvertible](https://github.com/Narumikazuchi/Common/wiki/IConvertible)