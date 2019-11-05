### Use separately of WhiteLabel

#### Install

You can install this component via NuGet:

```
Install-Package Softeq.XToolkit.Permissions
```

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

Default implementation handles a set of predefined permissions (see below) and has additional behavior for request permissions are double-dialog check and open application settings when permissions Denied.

> Default implementation depends on [Plugin.Permissions](https://www.nuget.org/packages/Plugin.Permissions) and [Xam.Plugins.Settings](https://www.nuget.org/packages/Xam.Plugins.Settings)

---

#### iOS

Assembly: `Softeq.XToolkit.Permissions.iOS`

Predefined permissions:

Our enum   | Plugin.Permissions
-----------|--------------------
Camera     | Permission.Camera
Storage    | Permission.Storage
Photos     | Permission.Photos
LocationInUse | Permission.LocationWhenInUse
Notifications | -

Implementations:

- `PermissionsManager`
- `PermissionsService`

#### Android

Assembly: `Softeq.XToolkit.Permissions.Droid`

Predefined permissions:

Our enum   | Plugin.Permissions
-----------|--------------------
Camera     | Permission.Camera
Photos     | Permission.Storage
Storage    | Permission.Storage
LocationInUse | Permission.Location

Implementations:

- `PermissionsManager`
- `PermissionsService`
- `RequestResultHandler`