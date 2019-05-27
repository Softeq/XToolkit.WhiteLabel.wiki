Install: `Softeq.XToolkit.WhiteLabel` and `Softeq.XToolkit.Common` to Android project.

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

    public override IList<Assembly> SelectAssemblies()
    {
        return new List<Assembly> { GetType().Assembly };
    }

    protected override void ConfigureIoc(ContainerBuilder builder)
    {
        //services InstancePerLifetimeScope
        builder.PerLifetimeScope<PageNavigationService, IPageNavigationService>();
        builder.RegisterType<ViewLocator>();
        builder.PerLifetimeScope<DroidInternalSettings, IInternalSettings>();
        builder.PerLifetimeScope<ViewModelFactoryService, IViewModelFactoryService>();
        builder.PerLifetimeScope<BackStackManager, IBackStackManager>();

        //services InstancePerDependency
        builder.PerDependency<FrameNavigationService, IFrameNavigationService>();
        builder.PerDependency<DroidFragmentDialogService, IDialogsService>();
        builder.PerDependency<DefaultAlertBuilder, IAlertBuilder>();
        builder.PerDependency<DroidConsoleLogManager, ILogManager>();
        //builder.PerDependency<PermissionsDialogService, IPermissionsDialogService>();
	
        //view models InstancePerDependency
        builder.PerDependency<DetailsPageViewModel>();
        builder.PerDependency<MyCustomNamePage1ViewModel>();
        builder.PerDependency<MyCustomNamePage2ViewModel>();
    }
}
```

## Create Activity

1. Create `StartPageActivity.cs` in `ApplicationName.Droid.Views.Pages`

```csharp
[Activity(MainLauncher = true, Icon = "@mipmap/icon", NoHistory = true)]
public class SplashActivity : AppCompatActivity
{
    protected override void OnCreate(Bundle savedInstanceState)
    {
        base.OnCreate(savedInstanceState);

        var intent = new Intent(this, typeof(StartPageActivity));

        if (Intent?.Extras != null)
        {
            intent.PutExtras(Intent.Extras);
        }

        StartActivity(intent);
        Finish();
   }
}

[Activity(Theme = "@style/SplashTheme")]
public class StartPageActivity : ActivityBase<StartPageViewModel>
{
    protected override void OnCreate(Bundle savedInstanceState)
    {
        base.OnCreate(savedInstanceState);

        SetContentView(Resource.Layout.my_custom_name_page);
    }
}
```
```diff
+ Note: you have to inherit from ActivityBase<MyCustomNamePageViewModel>
```
2. Create `my_custom_name_page.xml` in `YourProjectName.Droid.Resources.layout`

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:minWidth="25px"
                android:minHeight="25px"
                android:background="#00ff00">
		<Button android:id="@+id/button2"
			android:layout_width="match_parent"
			android:layout_height="wrap_content"
			android:text="Button" />
</RelativeLayout>
```

After that, you have to be able to navigate to the first page.