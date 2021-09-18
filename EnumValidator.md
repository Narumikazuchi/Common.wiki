<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Checks an enum value against it's definitions to see if it's defined.  
```csharp
public static class EnumValidator
```

# Members
[IsDefined&lt;TEnum&gt;(TEnum)](#isdefinedtenum)  

# Methods
## IsDefined&lt;TEnum&gt;(TEnum)
Checks if the specified enum value is valid/defined in the enum.  
```csharp
System.Boolean IsDefined<TEnum>(TEnum) 
    where TEnum : System.Enum;
```