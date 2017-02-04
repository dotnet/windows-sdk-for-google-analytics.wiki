#Getting Started with the Windows SDK for Google Analytics&trade; 

## Supported platforms
The SDK can be used in any Windows 10 Universal app running on Windows desktop, phone, and Xbox One. 

There is also a C# Core SDK that you can use in Xamarin apps (for iOS/Android) or in desktop apps, not targeting Windows Store, that are written in C#. 

##Before you begin
For using the SDK, you will need:  
- A Google Analytics account and a registered property configured for [mobile app tracking](https://support.google.com/analytics/answer/2587086).  This Google help topic has [step by step instructions on how to create your account and register your property](https://support.google.com/analytics/answer/1008015?hl=en&ref_topic=3544906). 

- [Visual Studio 2015 w/ Update 3 and the Windows SDK](https://developer.microsoft.com/en-us/windows/downloads) for compiling the app to which you are adding tracking.


## Nuget packages 
The SDK ships as two nuget packages, you will need only one. 
The APIs, object models and features are the same across the packages; you just need to select based on the programming language you are using: 
* UWP.SDKforGoogleAnalytics.Managed is for C#  projects. 
* UWP.SDKforGoogleAnalytics.Native is for C++ and Javascript projects. This SDK can also be consumed from UWP C# apps, but the source is written in C++. 


##Adding Google Analytics to your App 

There are three steps to adding tracking to your existing app:

1. Update your manifest to support Internet (Client) capability. 
1. Install the NuGet package. 
1. Create a tracker and start tracking methods
 
Here are the steps, for each supported language: 

### Step 1: Add the Capabilities 
To add the Internet Client capability to your project, in Solution Explorer, double click in the package.appxmanifest file, and ensure the Internet Client Capability is checked  
 
[[images/Capabilities.png]]

### Step 2: Add the NuGet package
To add a NuGet package reference follow these steps:

In Solution Explorer, right click on the references menu item, and select "Manage NuGet Packages" from the drop-down.
[[images/ManageNuget.png]]

Using **nuget.org** as your package source, in the **Browse** tab enter _**UWP.SDKforGoogleAnalytics**_ and select the appropriate package (.Managed for C#, and .Native for C++ and Javascript) and then click **Install**  
[[images/NugetPackages.png]]

### Step 3: Create a tracker and start tracking interactions. 

To send your analytics to Google, instantiate a Tracker object; you can get this Tracker from the AnalyticsManager singleton in the SDK; you just need to pass the PropertyId for your property that you registered in the prerequisites steps.  Here is sample code for each language: 

C++ 
```cpp
auto tracker = AnalyticsManager::Current->CreateTracker("UA-39959XXX-N");
``` 

C# 
```csharp 
var tracker = AnalyticsManager.Current.CreateTracker(""UA-39959XXX-N");
``` 

Javascript 
```javascript

``` 

Once you have a tracker, you can send events to Google Analytics. You can use the fluent HitBuilder API to create different types of interactions.  Here are a few examples:

C++ 
```cpp
// send an event 
tracker->Send ( HitBuilder::CreateCustomEvent("test", "userclick", nullptr, 0)->Build());

//Send a screenview
tracker->ScreenName = "Welcome Page"; 
tracker->Send(HitBuilder::CreateScreenView()->Build());

// Send an exception 
tracker->Send(HitBuilder::CreateException("oops, something went wrong", false)->Build());
``` 

C# 
