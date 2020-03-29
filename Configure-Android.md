
## Install

- Install WL via [NuGet](https://www.nuget.org/packages/Softeq.XToolkit.WhiteLabel) or such as submodule.

## Nuget deps

Add to Droid csproj:

```xml
<PackageReference Include="Xamarin.AndroidX.AppCompat" Version="1.1.0" />
<PackageReference Include="Xamarin.AndroidX.Legacy.Support.Core.Utils" Version="1.0.0" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.LiveData" Version="2.2.0" />
```

## Configure project

Remove `MainActivity.cs`.

Create `MainApplication` in the root folder and paste the following code:

```cs
[Application]
public class MainApplication : MainApplicationBase
{
    protected MainApplication(IntPtr handle, JniHandleOwnership transer) : base(handle, transer)
    {
    }

    protected override IBootstrapper Bootstrapper => new CustomBootstrapper();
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
public class CustomBootstrapper : DroidBootstrapperBase
{
    protected override void ConfigureIoc(IContainerBuilder builder)
    {
        builder.Singleton<JsonSerializer, IJsonSerializer>(); // for save states

        // you can register any dependencies here
    }

    protected override IList<Assembly> SelectAssemblies()
    {
        return base.SelectAssemblies()
            .AddItem(GetType().Assembly); // for auto-registration ViewModels by Activities
    }
}
```

## Create and initialize Activity

- [Create Activity](Create-Activity)