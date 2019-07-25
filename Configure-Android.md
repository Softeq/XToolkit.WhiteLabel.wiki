
## Install

- Install WL via [NuGet](https://www.nuget.org/packages/Softeq.XToolkit.WhiteLabel) or such as submodule.

## Configure project

Remove `MainActivity.cs`.

Create `MainApplication` in the root folder and paste the following code:

```csharp
[Application]
public class MainApplication : MainApplicationBase
{
    protected MainApplication(IntPtr handle, JniHandleOwnership transer) : base(handle, transer)
    {
    }

    protected override IBootstrapper Bootstrapper => new CustomBootstrapper();

    protected override IList<Assembly> SelectAssemblies() => new List<Assembly>
    {
        GetType().Assembly // for auto-registration ViewModels by Activities
    };
}
```

Create `SplashActivity`:

```cs
[Activity(
    MainLauncher = true,
    NoHistory = true)]
public class SplashActivity : AppCompatActivity
{
    protected override void OnCreate(Bundle savedInstanceState)
    {
        base.OnCreate(savedInstanceState);

        // Entry point
        Dependencies.PageNavigationService
            .For<MainPageViewModel>()
            .Navigate();

        Finish();
    }
}
```

## Configure dependencies

Create custom Bootsrapper:

```cs
public class CustomBootstrapper : DroidBootstrapper
{
    protected override void ConfigureIoc(IContainerBuilder builder)
    {
        base.ConfigureIoc(builder);

        builder.Singleton<JsonSerializer, IJsonSerializer>();
        builder.Singleton<ConsoleLogManager, ILogManager>();
        builder.Singleton<PageNavigationService, IPageNavigationService>();
        builder.Singleton<BackStackManager, IBackStackManager>();
    }
}
```

## Create and initialize Activity

- [Create Activity](Create-Activity)