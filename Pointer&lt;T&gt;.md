<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Description
Represents a reference to a struct or a reference to a reference for a class.  
```csharp
public unsafe struct Pointer<T>
```  

# Members
## Defined
[Pointer(void*)](#pointervoid)  
[Pointer(System.IntPtr)](#pointersystemintptr)
[AddressOf(ref T)](#addressofref-t)  
[++(Pointer&lt;T&gt;)](#pointert)  
[--(Pointer&lt;T&gt;)](#--pointert)  
[+(Pointer&lt;T&gt;, System.Int64)](#pointert-systemint64)  
[-(Pointer&lt;T&gt;, System.Int64)](#-pointert-systemint64)  
[implicit Pointer&lt;T&gt;(System.IntPtr)](#implicit-pointertsystemintptr)  
[implicit Pointer&lt;T&gt;(void*)](#implicit-pointertvoid)  
[Address](#address)  
[Value](#value)  
[this[System.Int32]](#thissystemint32)  

# Constructors
## Pointer(void*)
Initializes a new instance of the ```Pointer<T>``` struct.  
```csharp
Pointer(void*);
```
## Pointer(System.IntPtr)
Initializes a new instance of the ```Pointer<T>``` struct.  
```csharp
Pointer(System.IntPtr);
```

# Methods
## AddressOf(ref T)
Creates a pointer from the address of the reference to the specified ```T```.  
```csharp
Pointer<T> AddressOf(ref T);
```

# Operators
## ++(Pointer&lt;T&gt;)
Increments the ```Pointer<T>``` position by 1 and returns the new ```Pointer<T>```.  
```csharp
Pointer<T> operator ++(Pointer<T>);
```

## --(Pointer&lt;T&gt;)
Decrements the ```Pointer<T>``` position by 1 and returns the new ```Pointer<T>```.  
```csharp
Pointer<T> operator --(Pointer<T>);
```

## +(Pointer&lt;T&gt;, System.Int64)
Increments the ```Pointer<T>``` position by the specified amount and returns the new ```Pointer<T>```.  
```csharp
Pointer<T> operator +(Pointer<T>, 
                      System.Int64);
```

## -(Pointer&lt;T&gt;, System.Int64)
Decrements the ```Pointer<T>``` position by the specified amount and returns the new ```Pointer<T>```.  
```csharp
Pointer<T> operator -(Pointer<T>, 
                      System.Int64);
```

## implicit Pointer&lt;T&gt;(System.IntPtr)
Implcitly casts the specified ```System.IntPtr``` into a ```Pointer<T>```.  
```csharp
implicit operator Pointer<T>(System.IntPtr);
```

## implicit Pointer&lt;T&gt;(void*)
Implcitly casts the specified ```void*``` into a ```Pointer<T>```.  
```csharp
implicit operator Pointer<T>(void*);
```


# Properties
## Address
Gets the current address of this ```Pointer<T>```.  
```csharp
System.IntPtr Address { get; }
```

## Value
Gets or sets the value of where the ```Pointer<T>``` currently points at.  
```csharp
T Value { get; set; }
```

# Indexers
## this[System.Int32]
Gets or sets the value of where the ```Pointer<T>``` at the offset specified by the index points at.  
```csharp
T this[System.Int32] { get; set; }
```