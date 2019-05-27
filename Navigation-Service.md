To navigate from viewmodel to viewmodel you can use the following code:

```csharp
//simple navigation
var _pageNavigationService = new PageNavigationService(viewLocator, jsonSerializer);
_pageNavigationService.NavigateToViewModel<MainPageViewModel>(shouldClearBackstack);
 
//navigation with parameter
_pageNavigationService.For<MainPageViewModel>()
                      .WithParam(x => x.ParameterName, parameterValue)
                      .Navigate(shouldClearBackstack);

//navigation with several parameters
_pageNavigationService.For<MainPageViewModel>()
                      .WithParam(x => x.Name, "Guy Fawkes")
                      .WithParam(x => x.Age, 15)
                      .WithParam(x => x.Gender, null)
                      .Navigate(shouldClearBackstack);
```