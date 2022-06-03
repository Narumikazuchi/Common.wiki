<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Represents a version instance that is not limited to numbers but instead allows for alphanumeric characters to be used.  
```csharp
public readonly struct AlphanumericVersion :
    ICloneable,
    IComparable,
    IComparable<AlphanumericVersion>,
#if PREVIEW
    IEqualityOperators<AlphanumericVersion, AlphanumericVersion>,
#endif
    IEquatable<AlphanumericVersion>,
#if PREVIEW
    IParseable<AlphanumericVersion>,
#endif
    IStructuralComparable,
    IStructuralEquatable
```

# Members
[Constructors](#constructors)  
[Clone()](#clone)  
[CompareTo(AlphanumericVersion)](#comparetoalphanumericversion)  
[Equals(AlphanumericVersion)](#equalsalphanumericversion)  
[Parse(String)](#parsestring)  
[Parse(String, System.IFormatProvider)](#parsestring-systemiformatprovider)  
[TryParse(String, out AlphanumericVersion)](#tryparsestring-out-alphanumericversion)  
[TryParse(String, System.IFormatProvider, out AlphanumericVersion)](#tryparsestring-systemiformatprovider-out-alphanumericversion)  
[Build](#build)  
[Major](#major)  
[Minor](#minor)  
[Revision](#revision)  

# Constructors
## AlphanumericVersion(Int64 or String, [Int64 or String], [Int64 or String], [Int64 or String])
Since the AlphanumericVersion can by it's nature also represent a ```System.Version```, it's constructors will accept either an ```Int64``` or a ```String``` for any of it's 4 parameters in any configuration needed. The output of the ```ToString()``` method can also be adjusted by using a specific pattern.

# Methods
## Clone()
Creates a new object which is an exact copy of this instance.  
Inherited from ```ICloneable```.  
```csharp
public Object Clone();
```  

## CompareTo(AlphanumericVersion)
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.  
Inherited from ```IComparable<T>```.  
```csharp
public Int32 CompareTo(AlphanumericVersion);
```  

## Equals(AlphanumericVersion)
Indicates whether the current object is equal to another object of the same type.  
Inherited from ```IEquatable<T>```.  
```csharp
public Boolean Equals(AlphanumericVersion);
```  

## Parse(String)
Parses the specified string into a new ```AlphanumericVersion``` instance.  
Inherited from ```IParseable<T>```.  
```csharp
public static AlphanumericVersion Parse(String);
```  

## Parse(String, System.IFormatProvider)
Parses the specified string into a new ```AlphanumericVersion``` instance.  
Inherited from ```IParseable<T>```.  
```csharp
public static AlphanumericVersion Parse(String, System.IFormatProvider);
```  

## TryParse(String, out AlphanumericVersion)
Parses the specified string into a new ```AlphanumericVersion``` instance.  
Inherited from ```IParseable<T>```.  
```csharp
public static Boolean TryParse(String, out AlphanumericVersion);
```  

## TryParse(String, System.IFormatProvider, out AlphanumericVersion)
Parses the specified string into a new ```AlphanumericVersion``` instance.  
Inherited from ```IParseable<T>```.  
```csharp
public static AlphanumericVersion Parse(String, System.IFormatProvider, out AlphanumericVersion);
```  

# Properties
## Build
Gets the third (3.) value of the version, commonly reffered to as "build"-number.  
```csharp
public String Build { get; }
```  

## Major
Gets the first (1.) value of the version, commonly reffered to as "major"-number.  
```csharp
public String Major { get; }
```  

## Minor
Gets the second (2.) value of the version, commonly reffered to as "minor"-number.  
```csharp
public String Minor { get; }
```  

## Revision
Gets the fourth (4.) value of the version, commonly reffered to as "revision"-number.  
```csharp
public String Revision { get; }
```  

#### See also
[System.Version](https://docs.microsoft.com/en-us/dotnet/api/system.version)