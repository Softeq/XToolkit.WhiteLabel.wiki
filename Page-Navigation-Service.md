To navigate from ViewModel to ViewModel you can use the following code:

### Simple Navigation

```csharp
var _pageNavigationService = new PageNavigationService(viewLocator, jsonSerializer);
_pageNavigationService.NavigateToViewModel<MainPageViewModel>(shouldClearBackstack);
```
 
### Navigation with parameter

```csharp
_pageNavigationService.For<MainPageViewModel>()
                      .WithParam(x => x.ParameterName, parameterValue)
                      .Navigate(shouldClearBackstack);
```

### Navigation with several parameters

```csharp
_pageNavigationService.For<MainPageViewModel>()
                      .WithParam(x => x.Name, "Guy Fawkes")
                      .WithParam(x => x.Age, 15)
                      .WithParam(x => x.Gender, null)
                      .Navigate(shouldClearBackstack);
```

```diff
- Use only simple models as parameters, because they can be de/serialized.
```