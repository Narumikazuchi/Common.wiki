<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Variants
[EventHandler&lt;TSender&gt;](#eventhandlertsender)  
[EventHandler&lt;TSender, TEventArgs&gt;](#eventhandlertsender-teventargs)  

## EventHandler&lt;TSender&gt;
Represents the method that will handle an event without event data.  
```csharp
public delegate void EventHandler<TSender>([System.Diagnostics.CodeAnalysis.MaybeNull] TSender? sender, 
                                           [System.Diagnostics.CodeAnalysis.MaybeNull] EventArgs? e);
```  

## EventHandler&lt;TSender, TEventArgs&gt;
Represents the method that will handle an event with certain event data.  
```csharp
public delegate void EventHandler<TSender, TEventArgs>([System.Diagnostics.CodeAnalysis.MaybeNull] TSender? sender, 
                                                       [System.Diagnostics.CodeAnalysis.MaybeNull] TEventArgs? e)
    where TEventArgs : EventArgs;
```