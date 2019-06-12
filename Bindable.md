
- `IBindable` - a common contract for everyone who wants to use bindings (and tasty extensions for it).
- `IBindableOwner` - a contract for each Bindable View that provides a mechanism for control `DataContext`.
- `DataContext` - data context for an element when it participates in data binding.

`Data context` is a concept that allows elements to inherit information from their parent elements about the data source that is used for binding, as well as other characteristics of the binding, such as the path.

Each `Bindable*` view must provide a contract to add bindings safe, such as `SetBindings()` method.

// TODO: