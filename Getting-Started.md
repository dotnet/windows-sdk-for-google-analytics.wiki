#Getting Started with the Windows SDK for Google Analytics&trade; 

## Supported platforms
The SDK can be used in any Windows 10 Universal App, including those running on Windows desktop, phone, Xbox One, and HoloLens. 

There is also a C# Core library that you can use in Xamarin apps (for Android and iOS) and in desktop apps written in C#, such as Windows Forms or WPF applications.  

##Before you begin
For using the SDK, you will need:  
- A Google Analytics account and a registered property configured for [mobile app tracking](https://support.google.com/analytics/answer/2587086).  
This Google help topic has [instructions on how to create your account and register your property](https://support.google.com/analytics/answer/1008015?hl=en&ref_topic=3544906). 

- [Visual Studio 2015 w/ Update 3 and the Windows SDK](https://developer.microsoft.com/en-us/windows/downloads) for compiling the app to which you are adding tracking.


## Nuget packages 
The SDK ships as two nuget packages, you will need only one. 
The APIs, object models and features are the same across the packages; you just need to select based on the programming language you are using: 
* [UWP.SDKforGoogleAnalytics.Managed](https://www.nuget.org/packages/UWP.SDKforGoogleAnalytics.Managed) is for C#  projects. 
* [UWP.SDKforGoogleAnalytics.Native](https://www.nuget.org/packages/UWP.SDKforGoogleAnalytics.Native) is for C++ and Javascript projects. This SDK can also be consumed from UWP C# apps, but the source is written in C++. 


##Adding Google Analytics to your App 
There are four simple steps required to add analytics to your app:
1. Update your manifest to support Internet (Client) capability. 
1. Install the NuGet package. 
1. Configure your Analytics Manager 
1. Create a tracker and send the interactions
 
Here are the steps, for each supported language: 

### Step 1: Add the Internet (Client) Capability to your manifest
To add the Internet Client capability to your project, in Solution Explorer, double click in the package.appxmanifest file, tap in the Capabilities tab, and ensure the Internet (Client) Capability is checked  
 
[[images/Capabilities.png]]

### Step 2: Add the NuGet package
To add a NuGet package reference follow these steps:

1. In Solution Explorer, right click on the references menu item, and select "Manage NuGet Packages" from the drop-down.

   [[images/ManageNuget.png]]

1. Using **nuget.org** as your package source, in the **Browse** tab enter _**UWP.SDKforGoogleAnalytics**_ to narrow it down to our pag
1. Select the appropriate package (**.Managed** for C#, and **.Native** for C++ and Javascript) and then click **Install**
   [[images/NugetPackages.png]]


### Step 3: Configure your AnalyticsManager.
AnalyticsManager platform specific infrastructure and global configuration for your trackers. Using AnalyticsManager you can choose your **DispatchPeriod** (if you want batching) or automatic handling of exceptions, and handling of application lifetime events (like suspend & resume).  Here are examples for configuring your manager:

C# 
```csharp 
AnalyticsManager.Current.IsDebug = true; //use only for debugging, returns detailed info on hits sent to analytics servers
AnalyticsManager.Current.DispatchPeriod = TimeSpan.Zero; ; //immediate mode, sends hits immediately AnalyticsManager.Current.ReportUncaughtExceptions = true; //catch unhandled exceptions and send the details
AnalyticsManager.Current.AutoAppLifetimeMonitoring = true; //handle suspend/resume and empty hit batched hits on suspend
``` 

C++  
```cpp 
// See property descriptions above in C# section 
AnalyticsManager::Current->ReportUncaughtExceptions = true;
Windows::Foundation::TimeSpan dispatchPeriod; 
dispatchPeriod.Duration = 30 /*seconds*/ * 10000000 ; /* in nanoseconds*/
AnalyticsManager::Current->DispatchPeriod = dispatchPeriod; 
AnalyticsManager::Current->AutoAppLifetimeMonitoring = true;
``` 

Javascript
```javascript
GoogleAnalytics.AnalyticsManager.current.isDebug = true;
GoogleAnalytics.AnalyticsManager.current.reportUncaughtExceptions = true;
GoogleAnalytics.AnalyticsManager.current.autoAppLifetimeMonitoring = true;

``` 


### Step 4: Create a Tracker and start sending the interactions. 
You can instantiate a Tracker from the AnalyticsManager singleton; you just need to pass the PropertyId for your mobile app. Here is sample code for each language: 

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
var tracker = GoogleAnalytics.AnalyticsManager.current.createTracker("UA-39959863-1");
``` 

Once you have a tracker, you can send hits to Google Analytics' servers. 
You can use the fluent HitBuilder API to create the different types of interactions.  
Here are a few basic examples:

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
```csharp 
// send a social interaction: 
App.Tracker.Send(HitBuilder.CreateSocialInteraction("facebook", "share", "http://googleanalyticssdk.codeplex.com").Build());

// send a timing event 
App.Tracker.Send(HitBuilder.CreateTiming("someaction", "loadtime", TimeSpan.FromSeconds(2)).Build());
``` 

Javascript 
```javascript 
//send a custom event 
 tracker.send(GoogleAnalytics.HitBuilder.createCustomEvent("test", "userclick", "", 0).build()); 

// send a timing
tracker.send(GoogleAnalytics.HitBuilder.createTiming("pageload", "index.html", 10, "").build()); 
``` 

##Next steps
Most of the snippets above come from the samples in the repo. Explore the samples, set some breakpoints, and have fun. <br /> 
You can also get more familiar with our SDK via our [documentation](
https://github.com/dotnet/windows-sdk-for-google-analytics/wiki/Documentation); it is a very quick easy read.  <br /> 

For further learning about all the measurements, checkout [Google's documentation](https://developers.google.com/analytics/devguides/collection/android/v4/) on all the measurements. The APIs should be similar and the concepts and parameters are the same. <br /> 