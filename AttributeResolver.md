<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Checks if a custom attribute is defined or fetches the custom attributes applied to a type, method, parameter etc.  
```csharp
public static class AttributeResolver
```

# Members
## Defined
[FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.Assembly)](#fetchallattributestattributesystemreflectionassembly)  
[FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.MemberInfo)](#fetchallattributestattributesystemreflectionmemberinfo)  
[FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.ParameterInfo)](#fetchallattributestattributesystemreflectionparameterinfo)  
[FetchSingleAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)](#fetchsingleattributetattributesystemreflectionparameterinfo)  
[FetchSingleAttribute&lt;TAttribute&gt;(System.Reflection.MemberInfo)](#fetchsingleattributetattributesystemreflectionmemberinfo)  
[FetchSingleAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)](#fetchsingleattributetattributesystemreflectionparameterinfo)  
[HasAttribute&lt;TAttribute&gt;(System.Reflection.Assembly)](#hasattributetattributesystemreflectionassembly)  
[HasAttribute&lt;TAttribute&gt;(System.Reflection.MemberInfo)](#hasattributetattributesystemreflectionmemberinfo)  
[HasAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)](#hasattributetattributesystemreflectionparameterinfo)  

# Methods
## FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.Assembly)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.Assembly.  
```csharp
public System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.MemberInfo)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.MemberInfo.  
```csharp
public System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## FetchAllAttributes&lt;TAttribute&gt;(System.Reflection.ParameterInfo)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.ParameterInfo.  
```csharp
public System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```
## FetchSingleAttribute&lt;TAttribute&gt;(System.Reflection.Assembly)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.Assembly.  
```csharp
public TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## FetchSingleAttribute&lt;TAttribute&gt;(System.Reflection.MemberInfo)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.MemberInfo.  
```csharp
public TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## FetchSingleAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.ParameterInfo.  
```csharp
public TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```
## HasAttribute&lt;TAttribute&gt;(System.Reflection.Assembly)
Checks if the specified System.Reflection.Assembly has at least one 'TAttribute' defined.  
```csharp
public System.Boolean HasAttribute<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## HasAttribute&lt;TAttribute&gt;(System.Reflection.MemberInfo)
Checks if the specified System.Reflection.MemberInfohas at least one 'TAttribute' defined.  
```csharp
public System.Boolean HasAttribute<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## HasAttribute&lt;TAttribute&gt;(System.Reflection.ParameterInfo)
Checks if the specified System.Reflection.ParameterInfohas at least one 'TAttribute' defined.  
```csharp
public System.Boolean HasAttribute<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```