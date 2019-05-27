### Create Storyboard

1. Create `MyCustomNamePageStoryboard` from `Solution folder -> Add -> New File -> iOS -> Storyboard`.
2. Open storyboard via Interface Builder(`MyCustomNamePageStoryboard -> Open With -> XCode Interface Builder`) 
3. Select `Identity Inspector` and update next properties:
    - `Class` to `MuCustomNamePageViewController.cs`     
    - `Storyboard Id` to `MuCustomNamePageViewController`

4. Setup `MyCustomNamePageViewConstroller` class:

```csharp
public partial class MyCustomNamePageViewController : ViewControllerBase<MyCustomNamePageViewModel>
{
    public MyCustomNamePageViewController(IntPtr handle) : base(handle)
    {
    }
}
```

**Note**: you have to inherit from `ViewControllerBase<MyCustomNamePageViewModel>`

**Note**: if you what to use storyboard you have to create constructor `MyCustomNamePageViewConstroller(IntPtr handle) : base(handle)`. If you load storyboard via code you have to create constructor without parameters.

After these steps, you should be able to navigate to `MyCustomNamePageViewModel`.