
Implementation of Bindings based on **MVVM Light Toolkit** that supports **.NET Standard**. For more details see [www.mvvmlight.net/doc](http://www.mvvmlight.net/doc)

## Use separately of WhiteLabel

### Install

You can install this component via NuGet:

```
Install-Package Softeq.XToolkit.Bindings
```

### Getting Started

To start using Bindings just add this code to your project:

#### iOS

in **AppDelegate.cs**

```csharp
public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
{
    // init factory for bindings
    BindingExtensions.Initialize(new AppleBindingFactory());

    ...

    return true;
}
```

#### Droid

```csharp
public abstract class MainApplicationBase : Application
{
    ...

    public override void OnCreate()
    {
        base.OnCreate();

        // init factory for bindings
        BindingExtensions.Initialize(new DroidBindingFactory());

        ...
    }

    ...
}
```

## More

- [Advanced Bindings](./Advanced-Bindings)
- [iOS & Android Collections](./iOS-&-Android-Collections)