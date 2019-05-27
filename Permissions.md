### Common Contracts

Assembly: `Softeq.XToolkit.Permissions`

Contract | Description | Implementation
---------|-------------|----------------
`IPermissionsManager` | Main interface for check/request permissions, for use in your logic | iOS, Android
`IPermissionsService` | Platform-specific logic for check/request permissions (for use permissions.plugin or custom implementation of permissions request) | iOS, Android
`IPermissionRequestHandler` | Android request permissions handler (delegated request from ActivityBase). | Android

- `Permission` - enum of permissions.
- `PermissionStatus` - enum of permission status.

### Default Platform-Specific implementation

Default implementation handles a set of permissions (`Camera, Storage, Photos, LocationInUse, Notifications`) and has additional behavior for request permissions are double-dialog check and open application settings when permissions Denied.

> Default implementation depends on [Plugin.Permissions](https://www.nuget.org/packages/Plugin.Permissions) and [Xam.Plugins.Settings](https://www.nuget.org/packages/Xam.Plugins.Settings)

---

Assembly: `Softeq.XToolkit.Permissions.iOS`

- `PermissionsManager`
- `PermissionsService`

Assembly: `Softeq.XToolkit.Permissions.Droid`

- `PermissionsManager`
- `PermissionsService`
- `RequestResultHandler`