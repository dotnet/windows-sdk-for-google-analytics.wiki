## Key concepts and object model  

At the highest level, here is how it works:  
- Within our SDK, each measurement is sent to Google Analytics as a set of parameter value pairs. You can think of these as an instance of the _**Hit**_ class, which contains a collection of key-value pairs and a time-stamp to be sent as a measurement. 
- This set of parameters is most often built using the _**HitBuilder**_ class. HitBuilder is a fluent API that provides convenient functions for building your parameters. Even with the simplest measure, like an event, it is more convenient to aggregate the date like this: 
```csharp 
   var data = HitBuilder.CreateCustomEvent("level", "completed", "level5", 32).Build();
```
than it would be to build the collection manually, like this:
```csharp 
   Dictionary<string, object> hit = new Dictionary<string, object>();
   hit.Add("t", "event"); hit.Add("ec", "level"); hit.Add("ea", "completed"); hit.Add("ev", 32); 
``` 
- Once you have added all the key-value-pairs you want to send with a measurement you can call HitBuilder.Build() and get the parameters to send, you pass this set of parameters to the _**Send()**_ method in **_Tracker_** class and this Tracker dispatches it to the server.  
- Tracker is the logical entity sending the data, but the underlying work to dispatch the request is done by the _**AnalyticsManager**_. 