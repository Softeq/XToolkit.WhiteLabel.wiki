Below is a rough roadmap for the future direction of WhiteLabel This will be a living document that is routinely updated as time and priorities change.

The list has been broken down into sections, some of which can be done in parallel and some sequentially. Each will have a rough overview of what’s covered and any development notes around approach.


### v2.0

Goals: Stability, Extensibility, Portability

- [x] New ImagePicker: [#104][5]
- [x] Push-Notifications library
- [x] Review Common (interfaces)
- [x] Clean up WL repo
- [x] Review [ObservableKeyGroupsCollection][0] [#170][170]
- [x] Resolve critical/major [issues][issues] [#174][174]
- [x] iOS: Add `BindableTableViewSource`, `BindableGroupedTableViewSource` [#166][166]
- [x] Android: Add `BindableGroupRecyclerViewAdapter` [#166][166]
- [x] Restore states for Activity/Fragmens
- [x] WL: Simplify setup [#183][183]
- [x] iOS: Extending bindable sources for more customization (cells naming, cells height) [improves/ios-view-sources](https://github.com/Softeq/XToolkit.WhiteLabel/tree/improves/ios-view-sources)
- [x] Add Connectivity library 
- [x] Create NuGet for Push-Notifications library
- [ ] WL: Improve error understanding during the setup

#### Playground
- [x] Migrate core functionality from WL Samples to the Playground
- [x] Review structure for the playground
- [x] Empty screen for playing
- [x] More samples for display collections and bindings [#166][166]
- [x] Dialogs (with styles)
- [x] Sample for `ImagePickerService`
- [x] iOS: Navigation without Auto Layout
- [x] iOS: Add sample for [GestureBehaviours][gestures] [#216](https://github.com/Softeq/XToolkit.WhiteLabel/pull/216)

#### Documentation
- [x] Documentation of common components ([API documentation][api-doc])
- [x] Host static documentation on WL Github Pages in separate (gh-pages) branch

#### Process
- [x] Review WL Azure DevOps jobs
- [x] Add contribution guidelines (PR, issues templates) [(*)][3]
- [x] Create NuGet packages with the new version

### Future

Road to Divine

- [ ] [#213](https://github.com/Softeq/XToolkit.WhiteLabel/pull/213) Move to C#8
- [ ] (in progress) Add Remove library [feature/remote](https://github.com/Softeq/XToolkit.WhiteLabel/tree/feature/remote)
- [ ] Discuss moving to [Multi-targeting][mt] (MS OS library guidance) (investigated by YP)
- [ ] Investigate of migration to [AndroidX](https://devblogs.microsoft.com/xamarin/androidx-for-xamarin/) (`FragmentFactory`, `FragmentContainerView`)
- [ ] Android: Add implementation for custom views
- [ ] Replace some functionality to [Xamarin.Essentials][4] [#167][167]
- [ ] Add Symbols for NuGet packages [(*)][nuget-symbol] (MS OS library guidance)
- [ ] Investigate of migration to [System.Text.Json](https://devblogs.microsoft.com/dotnet/try-the-new-system-text-json-apis/#user-content-performance) (`IJsonSerializer`) (investigated by YP)
- [ ] Stabilization XToolkit.Common (ability to export to the separate repo, for support all Xtoolkit components), WL will use only Common NuGet

[0]: https://github.com/Softeq/XToolkit.WhiteLabel/blob/master/Softeq.XToolkit.Common/Collections/ObservableKeyGroupsCollection.cs
[nuget-symbol]: https://docs.microsoft.com/en-us/nuget/create-packages/symbol-packages-snupkg
[api-doc]: https://softeq.github.io/XToolkit.WhiteLabel/api/Softeq.XToolkit.Bindings.html
[3]: https://help.github.com/en/articles/setting-guidelines-for-repository-contributors
[4]: https://docs.microsoft.com/en-us/xamarin/essentials/get-started?tabs=macos%2Candroid
[5]: https://github.com/Softeq/XToolkit.WhiteLabel/pull/104
[issues]: https://github.com/Softeq/XToolkit.WhiteLabel/issues
[mt]: https://docs.microsoft.com/en-us/dotnet/standard/library-guidance/cross-platform-targeting#multi-targeting
[gestures]: https://github.com/Softeq/XToolkit.WhiteLabel/blob/725cf71133b46cb9492659117102128a876db6c0/Softeq.XToolkit.Bindings.iOS/Gestures/BehaviourExtensions.cs#L10
[166]: https://github.com/Softeq/XToolkit.WhiteLabel/issues/166
[167]: https://github.com/Softeq/XToolkit.WhiteLabel/issues/167
[170]: https://github.com/Softeq/XToolkit.WhiteLabel/issues/170
[174]: https://github.com/Softeq/XToolkit.WhiteLabel/issues/174
[183]: https://github.com/Softeq/XToolkit.WhiteLabel/issues/183