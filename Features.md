## Key concepts and object model  

At the highest level, here is how it works:  
- Within our SDK, each measurement is sent to Google Analytics as a set of parameter value pairs. You can think of these as an instance of the _**Hit**_ class, which contains a collection of key-value pairs and a time-stamp to be sent as a measurement. 
- This set of parameters is most often built using the _**HitBuilder**_ class. HitBuilder is a fluent API that provides convenient functions for building your parameters. Even with the simplest measure, like an event, it is more convenient to collect the data like this: 
```csharp 
   var data = HitBuilder.CreateCustomEvent("level", "completed", "level5", 32).Build();
```
than it would be to build the collection manually, like this:
```csharp 
   Dictionary<string, object> hit = new Dictionary<string, object>();
   hit.Add("t", "event"); hit.Add("ec", "level"); 
   hit.Add("ea", "completed"); hit.Add("ev", 32); 
``` 
- Once you have aggregated the all the key-value-pairs for this Hit, , you pass the data to the _**Send()**_ method in **_Tracker_** class and this Tracker dispatches it to the server.  

- Tracker is the logical entity sending the data; but the underlying work to dispatch the request is done by the _**AnalyticsManager**_.  AnalyticsManager provides infrastructure to Trackers: it can handle system-wide configuration details, it also implements the proper dispatching of the data, and it also provides the events for tracking the status of each measurement sent event. Here is a canonical sample of using AnalyticsManager and Tracker. 
```csharp 
//Below is an example of common configuration options exposed by AnalyticsManager

//Automaticaly catch unhandled exceptions and send them to analytics server 
AnalyticsManager.Current.ReportUncaughtExceptions = true; 

//automatically handle suspend/resume (sends data on suspend) 
AnalyticsManager.Current.AutoAppLifetimeMonitoring = true;

// prevent http caching by appending a unique param every time. 
AnalyticsManager.Current.BustCache = true;

//After you have your defaults w/ Analytics Manager, 
//Create a tracker var tracker = GoogleAnalytics.AnalyticsManager.Current.CreateTracker("<PropertyId>");
//and start sending data.  
tracker.Send(HitBuilder.CreateEvent("level", "completed", "level5", 32).Build());
 

          
```
