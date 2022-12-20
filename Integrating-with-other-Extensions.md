# IStartPageExtension

To integrate an extension with StartPage, the plugin class that implements `Playnite.SDK.Plugins.GenericPlugin` needs to also implement `StartPage.SDK.IStartPageExtension` that is included in the [StartPage.SDK](https://www.nuget.org/packages/StartPage.SDK) package.

The [StartPage.SDK.Async](https://www.nuget.org/packages/StartPage.SDK.Async) package includes the `IAsyncStartPageControl` interface a StartPage view can implement to react to events like initialization and StartPage closing/opening asynchronously.

```csharp
public interface IStartPageExtension {
   // All views that you want to be available to StartPage.
   StartPageExtensionArgs GetAvailableStartPageViews();
   // Returns the actual view as a FrameworkElement.
   object GetStartPageView(string viewId, Guid instanceId);
   // If a view has its own settings, you can supply a settings view here.
   Control GetStartPageViewSettings(string viewId, Guid instanceId);
   // Called if a view is removed.
   void OnViewRemoved(string viewId, Guid instanceId);
}
```

By default, only one instance of a view can be added to StartPage. In this case, `instanceId` can be ignored. If a view is specifically indicating that multiple instances of it can be added, `instanceId` can be used to manage them. The `instanceId` is a random `Guid` that is generated for each view when `GetStartPageView(string viewId, Guid instanceId)` is called for a newly added view. This id is stored and re-used when the view is loaded the next time.

Examples for [GetAvailableStartPageViews()](https://github.com/felixkmh/StartPage-for-Playnite/blob/7db24ccec9bc7121fd4e7f8d58f07747b08a17a4/source/StartPage/LandingPageExtension.cs#L392-L439), [GetStartPageView()](https://github.com/felixkmh/StartPage-for-Playnite/blob/7db24ccec9bc7121fd4e7f8d58f07747b08a17a4/source/StartPage/LandingPageExtension.cs#L441-L503) and [GetStartPageSettingsView()](https://github.com/felixkmh/StartPage-for-Playnite/blob/7db24ccec9bc7121fd4e7f8d58f07747b08a17a4/source/StartPage/LandingPageExtension.cs#L505-L512).

## StartPageExtensionArgs

```csharp
public class StartPageExtensionArgs {
   // The name of your extension. Is used as the header for the submenu that lists all available views.
   public string ExtensionName { get; set; }
   // List of arguments of available views.
   public IEnumerable<StartPageViewArgsBase> Views { get; set; }
}
```

### StartPageViewArgsBase

```csharp
public class StartPageViewArgsBase {
   // Id for the view that uniquely identifies it within your extension.
   public string ViewId { get; set; }
   // Name for the view displayed in StartPage.
   public string Name { get; set; }
   // Optional description that will be displayed as a tooltip.
   public string Description { get; set; }
   // Indicates whether IStartPageExtension.GetStartPageViewSettings(string viewId, Guid instanceId)
   // will return a settings view for the view with Id viewId. False by default.
   public bool HasSettings { get; set; };
   // Indicates whether multiple instances of this view can be used at the same time. False by default.
   public bool AllowMultipleInstances { get; set; };
}
```

# IStartPageControl

Optionally, views and/or their DataContext can implement `StartPage.SDK.IStartPageControl` to be notified when StartPage is opened and closed, or when the day changes.

```csharp
public interface IStartPageControl {
   void OnStartPageOpened();
   void OnStartPageClosed();
   void OnDayChanged(DateTime newTime);
}
```