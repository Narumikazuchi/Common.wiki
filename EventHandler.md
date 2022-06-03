<em>Assembly: Narumikazuchi.dll</em>  
<em>Namespace: Narumikazuchi</em>  
  
# Variants
[EventHandler&lt;TSender&gt;](#eventhandlertsender)  
[EventHandler&lt;TSender, TEventArgs&gt;](#eventhandlertsender-teventargs)  

## EventHandler&lt;TSender&gt;
Represents the method that will handle an event without event data.  
```csharp
public delegate void EventHandler<TSender>(TSender? sender, 
                                           EventArgs? eventArgs);
```  

## EventHandler&lt;TSender, TEventArgs&gt;
Represents the method that will handle an event with certain event data.  
```csharp
public delegate void EventHandler<TSender, TEventArgs>(TSender? sender, 
                                                       TEventArgs? eventArgs)
    where TEventArgs : EventArgs;
```