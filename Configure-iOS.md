## Install

- Install WL via [NuGet](https://www.nuget.org/packages/Softeq.XToolkit.WhiteLabel) or such as submodule.

## Configure AppDelegate

Copy and replace AppDelegate:

```csharp
[Register(nameof(AppDelegate))]
public class AppDelegate : AppDelegateBase
{
    private UINavigationController _rootNavigationController;

    public override bool FinishedLaunching(UIApplication app, NSDictionary options)
    {
        var _ = base.FinishedLaunching(app, options);

        // Init navigation
        _rootNavigationController = new UINavigationController();

        Window = new UIWindow(UIScreen.MainScreen.Bounds)
        {
            RootViewController = _rootNavigationController
        };
        Window.MakeKeyAndVisible();

        var navigationService = Dependencies.PageNavigationService;
        navigationService.Initialize(Window.RootViewController);

        // Entry point
        navigationService.For<MainPageViewModel>().Navigate();

        return true;
    }

    protected override IBootstrapper Bootstrapper => new CustomBootstrapper();
}
```

## Configure dependencies

Create custom Bootsrapper:

```cs
public class CustomBootstrapper : IosBootstrapperBase
{
    protected override IList<Assembly> SelectAssemblies()
    {
        return base.SelectAssemblies()
            .AddItem(GetType().Assembly); // for auto-registration ViewModels by ViewControllers
    }

    protected override void ConfigureIoc(IContainerBuilder builder)
    {
        // you can register any dependencies here
    }
}
```

## Create and initialize Storyboard

- [Create Storyboard/ViewController](Create-Storyboard-ViewController)