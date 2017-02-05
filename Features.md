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
   hit.Add("t", "event");  //type of interaction  
   hit.Add("ec", "level"); // event category 
   hit.Add("ea", "completed"); // event action 
   hit.Add("el" , "level5"); // event label 
   hit.Add("ev", 32);  //event value 
``` 
- Once you have aggregated the all the key-value-pairs for this Hit, , you pass the data to the _**Send()**_ method in **_Tracker_** class and this Tracker dispatches it to the server.  

```csharp 
   //sending the data we got from our prior CreateCustomEvent call 
   tracker.Send ( data ); 
```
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
//Create a tracker 
var tracker = GoogleAnalytics.AnalyticsManager.Current.CreateTracker("<PropertyId>"); 
```
- When sending all these measurement data, you also want to send information about the OS or hardware your app is running in, _**PlatformInfoProvider**_ takes care of this. You might not need to interact much with this class, but it is there supporting the AnalyticsManager. 

In a nutshell, that is how our object model works.  Let's now discuss the different kinds of interactions, and some of the shared,higher level features in the SDK.  

## Google Analytics documentation 
Through out this journey, keep in mind that Google has ample [documentation](https://developers.google.com/analytics/devguides/platform/)on all the features, the best practices, etc.  
When reading the docs, consider our object model is most similar to the [Android SDK](https://developers.google.com/analytics/devguides/collection/protocol/), and we use the [measurement protocol](https://developers.google.com/analytics/devguides/collection/protocol/). 
