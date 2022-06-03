<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
<em>Class: ExceptionHelpers</em>  
  
# Extensions
[ExtractInformation(System.Exception)](#extractinformationsystemexception)  
[ThrowIfNotCastable&lt;TAny, TResult&gt;(TAny, System.String, System.String)](#throwifnotcastabletany-tresulttany-systemstring-systemstring)  
[ThrowIfNullOrEmpty(System.String, System.String, System.String)](#throwifnulloremptysystemstring-systemstring-systemstring)  
[ThrowIfOutOfRange&lt;TComparable&gt;(TComparable, TComparable, TComparable, System.String, System.String)](#throwifoutofrangetcomparabletcomparable-tcomparable-tcomparable-systemstring-systemstring)  

# Methods
## ExtractInformation(System.Exception)
Extracts ordered information about all function calls that happened up to this exception.  
```csharp
public static ExceptionInformation ExtractInformation(this System.Exception);
```  
  
## ThrowIfNotCastable&lt;TAny, TResult&gt;(TAny, System.String, System.String)
Throws an ```InvalidCastException``` if the type ```TAny``` is not castable to the type ```TResult```. Otherwise does nothing.  
```csharp
public static void ThrowIfNotCastable<TAny, TResult>(this TAny,
                                                     [System.String],
                                                     [System.String]);
```  
  
## ThrowIfNullOrEmpty(System.String, System.String, System.String)
Throws a ```NullReferenceException``` if the input ```System.String``` is either ```null``` or empty (includes only whitespace). Otherwise does nothing.  
```csharp
public static void ThrowIfNullOrEmpty(this System.String,
                                      [System.String],
                                      [System.String]);
```  
  
## ThrowIfOutOfRange&lt;TComparable&gt;(TComparable, TComparable, TComparable, System.String, System.String)
Throws a ```ArgumentOutOfRangeException``` if the input ```TComparable``` is either less than the ```lowBound``` or higher than the ```highBound```. Otherwise does nothing.  
```csharp
public static void ThrowIfOutOfRange<TComparable>(this TComparable,
                                                  TComparable,
                                                  TComparable,
                                                  [System.String],
                                                  [System.String]);
```  
  