- `IBindableOwner` - a common contract for everyone who wants to use bindings (and tasty extensions for it).
- `IBindable` - a contract for each Bindable View that provides a mechanism for control `DataContext`.
- `DataContext` - data context for an element when it participates in data binding.

`Data context` is a concept that allows elements to inherit information from their parent elements about the data source that is used for binding, as well as other characteristics of the binding, such as the path.

Each `Bindable*` view must provide a contract to add bindings safe, such as `SetBindings()` method.

// TODO:

## Create custom View contains Bindings

Need to implement `IBindable` interface.

Basic:
```cs
public class CustomView : AnyPlatformUIObject, IBindable
{
    public CustomView()
    {
        Bindings = new List<Binding>();
    }

    public object DataContext { get; set; }

    public List<Binding> Bindings { get; }

    public virtual void SetBindings()
    {
        // set your bindings here
    }
}
```

Add ViewModel property for typed DataContext:
```cs
protected TViewModel ViewModel => (TViewModel) DataContext;
```

Can be setup:
```cs
var view = new CustomView<My>();

```

Add using:
`using Softeq.XToolkit.Bindings.Extensions;`

Use extention methods:
```cs
view.SetDataContext(default(TViewModel));
```

