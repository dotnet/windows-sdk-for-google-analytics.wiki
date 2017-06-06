# Usage of the Google Analytics SDK

## (Mobile Google analytics) Set Custom Dimension

> var myTracker = GoogleAnalytics.AnalyticsManager.Current.CreateTracker("UA-XXXXXX-1");<br>
> myTracker.ScreenName = "Images";<br>
> var hit = GoogleAnalytics.HitBuilder.CreateScreenView();<br>
> hit.SetCustomDimension(1, "Test");<br>
> myTracker.Send(hit.Build());<br>


## (Mobile Google analytics) Set Custom Metric

> var myTracker = GoogleAnalytics.AnalyticsManager.Current.CreateTracker("UA-XXXXXX-1");<br>
> myTracker.ScreenName = "Images";<br>
> var hit = GoogleAnalytics.HitBuilder.CreateScreenView();<br>
> hit.SetCustomMetric(1, 1);<br>
> myTracker.Send(hit.Build());<br>