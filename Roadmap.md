Below is a rough roadmap for the future direction of WhiteLabel This will be a living document that is routinely updated as time and priorities change.

The list has been broken down into sections, some of which can be done in parallel and some sequentially. Each will have a rough overview of what’s covered and any development notes around approach.


### v2.0

- [x] New ImagePicker: https://github.com/Softeq/XToolkit.WhiteLabel/pull/104
- [x] Push-Notifications library (need to upload to WL)
- [ ] Review Common (interfaces)
- [ ] Review [ObservableKeyGroupsCollection][0]
- [ ] Clean up WL repo

#### Playground
- [x] Migrate core functionality from WL Samples to the Playground
- [x] Review structure for the playground

#### Documentation
- [ ] Documentation of common components ([documentation][2])
- [ ] Host static documentation on WL Github Pages in separate (gh-pages) branch

#### Process
- [x] Review WL Azure DevOps jobs
- [ ] Add contribution guidelines (PR, issues templates) [(*)][3]
- [ ] Create NuGet packages with the new version

### Future

- [ ] Create NuGet for Push-Notifications library
- [ ] Add Symbols for NuGet packages [(*)][1]
- [ ] Stabilization XToolkit.Common (ability to export to the separate repo, for support all Xtoolkit components), WL will use only Common NuGet

[0]: https://github.com/Softeq/XToolkit.WhiteLabel/blob/master/Softeq.XToolkit.Common/Collections/ObservableKeyGroupsCollection.cs
[1]: https://docs.microsoft.com/en-us/nuget/create-packages/symbol-packages-snupkg
[2]: https://github.com/Softeq/XToolkit.WhiteLabel/tree/documentation
[3]: https://help.github.com/en/articles/setting-guidelines-for-repository-contributors
