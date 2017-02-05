## API Overview 

At the highest level, here are the key concepts to understand for our SDK: 
- Within our SDK, each measurement is sent to Google Analytics as a set of parameter value pairs.   
- This set of parameters is most often built using the _**HitBuilder**_ class.  Once you have added all the parameters you want to send with a measurement, you call HitBuilder's Build () method, and get the collection of value pairs, and send it to Google's servers using the _**Tracker **_class 
Each measurement sent to 

using HitBuilder 
The following classes do most of the heavy lifting for our Google Analytics SDK:
* **Tracker** sends the Hits (
**AnalyticsManager** provides shared infrasctr