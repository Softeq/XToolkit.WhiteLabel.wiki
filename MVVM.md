### ObservableObject

The [ObservableObject](https://github.com/Softeq/XToolkit.WhiteLabel/blob/master/Softeq.XToolkit.Common/ObservableObject.cs) is the base class for all the objects that need to notify that a property has changed. This class contains a typical implementation of the [INotifyPropertyChanged](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged?view=netstandard-2.0) interface.

All view-model and model classes inherit from this object.

### ViewModelBase

This [ViewModelBase](https://github.com/Softeq/XToolkit.WhiteLabel/blob/master/Softeq.XToolkit.WhiteLabel/Mvvm/ViewModelBase.cs) is the base class for all page view-models in the application.