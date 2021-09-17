# Variants
[EventHandler<TSender>](#EventHandler<TSender>)  
[EventHandler<TSender, TEventArgs>](#EventHandler<TSender,-TEventArgs>)  

## EventHandler<TSender>
Represents the method that will handle an event without event data.  
```csharp
delegate void EventHandler<TSender>([System.Diagnostics.CodeAnalysis.DisallowNull] TSender sender, 
                                    [System.Diagnostics.CodeAnalysis.MaybeNull] EventArgs? e);
```  

## EventHandler<TSender, TEventArgs>
Represents the method that will handle an event with certain event data.  
```csharp
delegate void EventHandler<TSender>([System.Diagnostics.CodeAnalysis.DisallowNull] TSender sender, 
                                    [System.Diagnostics.CodeAnalysis.MaybeNull] TEventArgs? e)
    where TEventArgs : EventArgs;
```