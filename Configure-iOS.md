## Configure AppDelegate file
Copy and replace AppDelegate:

```csharp
[Register(nameof(AppDelegate))]
public class AppDelegate : AutoRegistrationAppDelegate
{
    public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
    {
        var result = base.FinishedLaunching(application, launchOptions);

        return result;
    }

    protected override IList<Assembly> SelectAssemblies() => new List<Assembly>
    {
        GetType().Assembly
    };

    protected override void ConfigureIoc(ContainerBuilder builder)
    {
        // core
        Bootstrapper.Configure(builder);

        builder.PerDependency<IosConsoleLogManager, ILogManager>();
    }
}
```

## Create and initialize Storyboard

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

After these steps, you should be able to navigate to `MyCustomNamePageViewModel`.