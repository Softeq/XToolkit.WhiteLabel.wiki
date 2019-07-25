
## Install

- Install WL via [NuGet](https://www.nuget.org/packages/Softeq.XToolkit.WhiteLabel) or such as submodule.


## Configure AppDelegate

Copy and replace AppDelegate:

```csharp
[Register(nameof(AppDelegate))]
public class AppDelegate : AppDelegateBase
{
    private UINavigationController _rootNavigationController;

    public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
    {
        var _ = base.FinishedLaunching(application, launchOptions);

        // Init navigation
        _rootNavigationController = new UINavigationController();

        Window = new UIWindow(UIScreen.MainScreen.Bounds)
        {
            RootViewController = _rootNavigationController
        };
        Window.MakeKeyAndVisible();

        var navigationService = Dependencies.Container.Resolve<IPageNavigationService>();
        navigationService.Initialize(Window.RootViewController);

        // Entry point
        navigationService.For<MainPageViewModel>().Navigate();

        return true;
    }

    protected override IBootstrapper Bootstrapper => new CustomBootstrapper();

    protected override IList<Assembly> SelectAssemblies() => new List<Assembly>
    {
        GetType().Assembly // for auto-registration ViewModels by ViewControllers
    };
}
```

## Configure dependencies

Create custom Bootsrapper:

```cs
public class CustomBootstrapper : IosBootstrapper
{
    protected override void ConfigureIoc(IContainerBuilder builder)
    {
        base.ConfigureIoc(builder);

        builder.Singleton<PageNavigationService, IPageNavigationService>();
        builder.Singleton<ConsoleLogManager, ILogManager>();
        builder.Singleton<BackStackManager, IBackStackManager>();
    }
}
```

## Create and initialize Storyboard

- [Create Storyboard/ViewController](Create-Storyboard-ViewController)