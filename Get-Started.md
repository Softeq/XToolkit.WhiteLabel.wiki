## Get Started

Before starting you have to have three projects.
1. ApplicationName(Should be .Net Standart project) which will be include your shared viewModels
2. ApplicationName.iOS
3. ApplicationName.Droid

### Configuring shared logic

#### Create ViewModel

Create class `MyCustomNamePageViewModel` in `ApplicationName.ViewModels` folder.

```csharp
public class MyCustomNamePageViewModel : ViewModelBase
{
}
```
```diff
+ Note: you have to inherit from ViewModelBase
```
