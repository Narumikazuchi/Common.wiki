<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Enumerates through enum values.  
```csharp
public static class EnumEnumerator
```

# Members
[EnumerateFlags&lt;TEnum&gt;(TEnum)](#enumerateflagstenumtenum)  
[EnumerateValues&lt;TEnum&gt;()](#enumeratevaluestenum)  

# Methods
## EnumerateFlags&lt;TEnum&gt;(TEnum)
Enumerates the flags, which are set in the input value. 
```csharp
public static System.Collections.Generic.IEnumerable<TEnum> EnumerateFlags<TEnum>(TEnum)
    where TEnum : System.Enum;
```

## EnumerateValues&lt;TEnum&gt;()
Enumerates through all values defined for the ```TEnum```.  
```csharp
public static System.Collections.Generic.IEnumerable<TEnum> EnumerateValues<TEnum>()
    where TEnum : System.Enum;
```