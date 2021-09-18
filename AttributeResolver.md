<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Checks if a custom attribute is defined or fetches the custom attributes applied to a type, method, parameter etc.  
```csharp
public static class AttributeResolver
```

# Members
## Defined
[FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.Assembly)](#fetchallattributessystemreflectionassembly)  
[FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.MemberInfo)](#fetchallattributessystemreflectionmemberinfo)  
[FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.ParameterInfo)](#fetchallattributessystemreflectionparameterinfo)  
[FetchOnlyAllowedAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)](#fetchonlyallowedattributesystemreflectionparameterinfo)  
[FetchOnlyAllowedAttribute&lt;TAttribute&gt;(System.Reflection.MemberInfo)](#fetchonlyallowedattributesystemreflectionmemberinfo)  
[FetchOnlyAllowedAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)](#fetchonlyallowedattributesystemreflectionparameterinfo)  
[HasAttribute&lt;TAttribute&gt;(System.Reflection.Assembly)](#hasattributesystemreflectionassembly)  
[HasAttribute&lt;TAttribute&gt;(System.Reflection.MemberInfo)](#hasattributesystemreflectionmemberinfo)  
[HasAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)](#hasattributesystemreflectionparameterinfo)  

# Methods
## FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.Assembly)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.Assembly.  
```csharp
System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.MemberInfo)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.MemberInfo.  
```csharp
System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.ParameterInfo)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.ParameterInfo.  
```csharp
System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```
## FetchOnlyAllowedAttribute&lt;TAttribute&gt;(System.Reflection.Assembly)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.Assembly.  
```csharp
TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## FetchOnlyAllowedAttribute&lt;TAttribute&gt;(System.Reflection.MemberInfo)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.MemberInfo.  
```csharp
TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## FetchOnlyAllowedAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.ParameterInfo.  
```csharp
TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```
## HasAttribute&lt;TAttribute&gt;(System.Reflection.Assembly)
Checks if the specified System.Reflection.Assembly has at least one 'TAttribute' defined.  
```csharp
System.Boolean HasAttribute<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## HasAttribute&lt;TAttribute&gt;(System.Reflection.MemberInfo)
Checks if the specified System.Reflection.MemberInfohas at least one 'TAttribute' defined.  
```csharp
System.Boolean HasAttribute<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## HasAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)
Checks if the specified System.Reflection.ParameterInfohas at least one 'TAttribute' defined.  
```csharp
System.Boolean HasAttribute<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```