## Configure iOS

#### Configure AppDelegate file
Copy and replace AppDelegate:

```csharp
[Register("AppDelegate")]
public class AppDelegate : AppDelegateBase
{
    public override UIWindow Window { get; set; }

    public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
    {
        var result = base.FinishedLaunching(application, launchOptions);
        return result;
    }

    public override IList<Assembly> SelectAssemblies()
    {
        return new List<Assembly> { GetType().Assembly };
    }

    public override void ConfigureIoc(ContainerBuilder builder)
    {
        //services InstancePerLifetimeScope
        builder.PerLifetimeScope<StoryboardPageNavigation, IPageNavigationService>();
        builder.PerLifetimeScope<StoryboardViewLocator, IViewLocator>()
               .WithParameter(new TypedParameter(typeof(Func<UIViewController, UIViewController>), GetRootViewFinder()));

        //services InstancePerDependency
        builder.PerDependency<IPermissionsDialogService, IPermissionsDialogService>();
        builder.PerDependency<StoryboardDialogsService, IDialogsService>();
        builder.PerDependency<IosConsoleLogManager, ILogManager>();

        //view models
        builder.PerDependency<MyCustomNamePage1ViewModel>();
        builder.PerDependency<MyCustomNamePage2ViewModel>();
    }

    private static Func<UIViewController, UIViewController> GetRootViewFinder()
    {
        UIViewController Func(UIViewController controller)
        {
            if (controller.PresentedViewController != null)
            {
                var presentedViewController = controller.PresentedViewController;
                return Func(presentedViewController);
            }

            switch (controller)
            {
                case UINavigationController navigationController:
                    return Func(navigationController.VisibleViewController);
                case UITabBarController tabBarController:
                    return Func(tabBarController.SelectedViewController);
            }

            return controller;
        }

        return Func;
    }
}
```

#### Create and initialize Storyboard

1. Create `MyCustomNamePage1ViewConstroller` class

```csharp
public partial class MyCustomNamePageViewController : ViewControllerBase<MyCustomNamePageViewModel>
{
    public MyCustomNamePageViewController(IntPtr handle) : base(handle)
    {
    }
}
```
```diff
+ Note: you have to inherit from ViewControllerBase<MyCustomNamePageViewModel>
```
```diff
+ Note: if you what to use storyboard you have to create constructor MyCustomNameViewConstroller(IntPtr handle) : base(handle). If you load storyboard via code you have to create constructor without parameters.
```

2. Create `MyCustomNameStoryboard` from `Pages folder-> Add-> New File-> iOS -> Storyboard`. Then open storyboard via Interface Builder(`MyCustomNameStoryboard -> Open With -> XCode Interface Builder`) select `Identity Inspector` and update next properties:
    1. `Class` to `MuCustomNamePageViewController.cs`     
    2. `Storyboard Id` to `MuCustomNameViewController`

After this steps you should be able to navigate to `MyCustomNamePageViewModel`.