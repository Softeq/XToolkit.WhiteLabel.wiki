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

- [Create Storyboard/ViewController](Create-Storyboard-ViewController)