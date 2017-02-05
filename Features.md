## Key concepts and object model  

At the highest level, here is how it works:  
- Within our SDK, each measurement is sent to Google Analytics as a set of parameter value pairs. You can think of these as an instance of the _**Hit**_ class, which contains a collection of key-value pairs and a time-stamp to be sent as a measurement. 
- This set of parameters is most often built using the _**HitBuilder**_ class. HitBuilder is a fluent API that provides convenient functions for building your parameters. For example, it is more convenient to send a screenview by calling
  ```csharp 
  HitBuilder.CreateScreenView ("Home").Build ();  
  ```
than it would be to build the collection manually like this:
```csharp 

``` 

- **_Tracker_** is the class you will use to send your measurements to the server. 
Each tracker represents a Google Property, 

Once you have added all the parameters you want to send with a measurement, you call HitBuilder's Build () method, and get the collection of value pairs, and send it to Google's servers using the _**Tracker **_class 
Each measurement sent to 

using HitBuilder 
The following classes do most of the heavy lifting for our Google Analytics SDK:
* **Tracker** sends the Hits (
**AnalyticsManager** provides shared infrasctr