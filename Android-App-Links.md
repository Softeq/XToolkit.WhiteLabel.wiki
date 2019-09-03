

Setup Activity:

```cs
[Activity(Theme = "@style/AppTheme", LaunchMode = LaunchMode.SingleTop)]
[IntentFilter(
    new[] { Intent.ActionView },
    AutoVerify = true,
    Categories = new[]
    {
        Intent.CategoryDefault,
        Intent.CategoryBrowsable
    },
    DataScheme = "https",
    DataHosts = new[]
    {
        "softeq.com"
    })]
```

Debug:

```
adb shell am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d "https://softeq.com/asd123"
```

Documentation:
- [Handling Android App Links](https://developer.android.com/training/app-links)