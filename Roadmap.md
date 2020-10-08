Below is a rough roadmap for the future direction of WhiteLabel This will be a living document that is routinely updated as time and priorities change.

The list has been broken down into sections, some of which can be done in parallel and some sequentially. Each will have a rough overview of what’s covered and any development notes around approach.


### v2.0

Goals: Stability, Extensibility, Portability

In Progress:
- [ ] WL: Improve error understanding during the setup
- [x] Tests for XToolkit.Common
- [x] Tests for XToolkit.Remote
- [ ] Tests for XToolkit.WhiteLabel [in progress]
- [x] Documentation XToolkit.Common
- [x] Documentation XToolkit.Remote
- [x] Replace some functionality to [Xamarin.Essentials](https://docs.microsoft.com/en-us/xamarin/essentials/get-started?tabs=macos%2Candroid) [#167](https://github.com/Softeq/XToolkit.WhiteLabel/issues/167)

ToDo:
- [ ] Android: Add implementation for custom views

#### Playground

#### Push Notifications

To Improve:

* [ ] Fix TODOs
* [ ] Android: try to simplify setup flow
* [ ] Create template project with setup for lib usage (possibly in WL)

#### Process

### Future

Road to Divine

- [ ] Stabilization XToolkit.Common (ability to export to the separate repo, for support all Xtoolkit components), WL will use only Common NuGet
- [ ] Discuss moving to [Multi-targeting](https://docs.microsoft.com/en-us/dotnet/standard/library-guidance/cross-platform-targeting#multi-targeting) (MS OS library guidance) (investigated by YP)
- [ ] Add Symbols for NuGet packages [(*)](https://docs.microsoft.com/en-us/nuget/create-packages/symbol-packages-snupkg) (MS OS library guidance)
- [ ] Investigate of migration to [System.Text.Json](https://devblogs.microsoft.com/dotnet/try-the-new-system-text-json-apis/#user-content-performance) (`IJsonSerializer`) [Migration](https://docs.microsoft.com/en-us/dotnet/standard/serialization/system-text-json-migrate-from-newtonsoft-how-to) (made [@wcoder](https://github.com/wcoder))