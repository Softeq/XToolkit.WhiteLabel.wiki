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

_OnChangeCharactersWithLengthAndCharsLimit_ - allows to apply limitations of length and/or input symbols on a UITextField, differently from LengthValidator this method will ignore input if it's invalid. Should be returned from ShouldChangeCharacters callback. (TODO: possibly should be merged with LengthValidator)

### Common.Droid

- **BoolToViewStateConverter**

#### Droid Extensions

- **ContextExtensions**
- **EditTextExtensions**:

_KeepFocusAtTheEndOfField_ - allows to move cursor to the end of text in EditText when it gains focus

_SetMaxLengthWithForbiddenSymbols_ - allows to apply limitations of length and/or input symbols on an EditText

- **IntentExtensions**:

_HandleIntentAction_ - provides a check of whether there is a component that can launch given intent

- **StringExtensions**: 

_FormatSpannable_ methods allow to apply multiple spans to a string