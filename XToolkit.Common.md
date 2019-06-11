The most common components without dependencies.
Almost all projects ~~can~~ should use this library.

## Use separately of WhiteLabel

### Install

You can install this component via NuGet:

```
Install-Package Softeq.XToolkit.Common
```

## Description

### Common

#### Collections

Class | Description
------|------------
ObservableRangeCollection | Represents a dynamic data collection that provides notifications when items get added, removed, or when the whole list is refreshed
ObservableItemContentRangeCollection | Additionally to notifications inherited from ObservableRangeCollection notifies when any of the items (INotifyPropertyChanged) is updated
ObservableKeyGroupsCollection | Grouping of items by key into ObservableRange
CollectionSorter | Order collection using Comparison
BiDictionary | Use this dictionary in case you need fast access to the key by value

#### Extensions

- **Assembly**
- **DateTime**
- **Dictionary**
- **Enumerable**
- **Enum**
- **Task**
- **StringExtensions**:

_GetInitialsForName_ - forms a string with initials for a given name string, can be used as text for avatar view

#### Helpers

- **HashHelper**
- **StringsHelper**
- **TagsHelper**

#### WeakObjects

Class | Description
------|------------
WeakAction | Stores an Action without causing a hard reference to be created to the Action's owner. The owner can be garbage collected at any time
WeakFunc | Stores a Func without causing a hard reference to be created to the Func's owner. The owner can be garbage collected at any time.
WeakReference | Weak reference for any object
WeakEventSubscription | Weak subscription for any event

#### Other

Class | Description
------|------------
Timer | Cross-platform timer
TaskReference | Use this class if you want to create a Task but don't want to start it immediately
GenericEventArgs | 
RelayCommand | Implementation of ICommand interface

### Common.iOS

#### iOS Extensions

- **DateTime** - DateTime to NSDate and back converter 
- **UIColor** 
- **UIViewController**
- **UITextFieldExtensions**:

### Common.Droid

- **BoolToViewStateConverter**

#### Droid Extensions

- **ContextExtensions**
- **EditTextExtensions**
- **IntentExtensions**
- **StringExtensions**