Bindings library was ported from MVVM Light toolkit.

Bindings provide a powerful and simple approach to use Mvvm in your applications.

// TODO:

### Rich examples

Applying two-way binding for iOS native control:

```cs
_datePicker = new UIDatePicker(CGRect.Empty);
_formatter = new NSDateFormatter();


var binding = this.SetBinding(
		() => ViewModel.PaymentDate,
		() => _datePicker.Date,
		BindingMode.TwoWay)
    .ConvertTargetToSource(date => _formatter.ToString(date)) // converter from NSDate to string
    .ObserveTargetEvent(nameof(UIDatePicker.ValueChanged))); // observe custom event
```