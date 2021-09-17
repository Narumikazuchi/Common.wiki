# Description
Checks if a custom attribute is defined or fetches the custom attributes applied to a type, method, parameter etc.  
```csharp
public static class AttributeResolver
```

# Members
[FetchAllAttributes<TAttribute>(System.Reflection.Assembly)](#fetchallattributes<tattribute>(system.reflection.assembly))  
[FetchAllAttributes<TAttribute>(System.Reflection.MemberInfo)](#fetchallattributes<tattribute>(system.reflection.memberinfo))  
[FetchAllAttributes<TAttribute>(System.Reflection.ParameterInfo)](#fetchallattributes<tattribute>(system.reflection.parameterinfo))  
[FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.ParameterInfo)](#fetchonlyallowedattribute<tattribute>(system.reflection.parameterinfo))  
[FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.MemberInfo)](#fetchonlyallowedattribute<tattribute>(system.reflection.memberinfo))  
[FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.ParameterInfo)](#fetchonlyallowedattribute<tattribute>(system.reflection.parameterinfo))  
[HasAttribute<TAttribute>(System.Reflection.Assembly)](#hasattribute<tattribute>(system.reflection.assembly))  
[HasAttribute<TAttribute>(System.Reflection.MemberInfo)](#hasattribute<tattribute>(system.reflection.memberinfo))  
[HasAttribute<TAttribute>(System.Reflection.ParameterInfo)](#hasattribute<tattribute>(system.reflection.parameterinfo))  

# Methods
## FetchAllAttributes<TAttribute>(System.Reflection.Assembly)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.Assembly.  
```csharp
System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## FetchAllAttributes<TAttribute>(System.Reflection.MemberInfo)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.MemberInfo.  
```csharp
System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## FetchAllAttributes<TAttribute>(System.Reflection.ParameterInfo)
Fetches all attributes of type 'TAttribute' from the specified System.Reflection.ParameterInfo.  
```csharp
System.Collections.Generic.IEnumerable<TAttribute> FetchAllAttributes<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```
## FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.Assembly)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.Assembly.  
```csharp
TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.MemberInfo)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.MemberInfo.  
```csharp
TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.ParameterInfo)
Fetches the only allowed attribute of type 'TAttribute' from the specified System.Reflection.ParameterInfo.  
```csharp
TAttribute FetchOnlyAllowedAttribute<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```
## HasAttribute<TAttribute>(System.Reflection.Assembly)
Checks if the specified System.Reflection.Assembly has at least one 'TAttribute' defined.  
```csharp
TAttribute HasAttribute<TAttribute>(System.Reflection.Assembly assembly)
    where TAttribute : System.Attribute;
```
## HasAttribute<TAttribute>(System.Reflection.MemberInfo)
Checks if the specified System.Reflection.MemberInfohas at least one 'TAttribute' defined.  
```csharp
TAttribute HasAttribute<TAttribute>(System.Reflection.MemberInfo member)
    where TAttribute : System.Attribute;
```
## HasAttribute<TAttribute>(System.Reflection.ParameterInfo)
Checks if the specified System.Reflection.ParameterInfohas at least one 'TAttribute' defined.  
```csharp
TAttribute HasAttribute<TAttribute>(System.Reflection.ParameterInfo parameter)
    where TAttribute : System.Attribute;
```