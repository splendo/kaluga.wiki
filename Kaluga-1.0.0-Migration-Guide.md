# Migrating to Kaluga 1.0
This is an overview of all the breaking changes made in Kaluga 1.0.0

## Common Code
Kaluga 1.0.0 moves to Kotlin 1.8 and enables the New Memory Model.
* Migrate from Coroutines `native-mt` dependencies to regular Coroutines dependencies
* Dependencies to `Stately` have been removed. For atomicity use [AtomicFU](https://github.com/Kotlin/kotlinx-atomicfu)
* Remove all `freeze()` calls as they no longer work.

## Base
* `TimeZone` has been renamed to `KalugaTimeZone`
* `Locale` has been renamed to `KalugaLocale`
* `ServiceMonitor` has been moved to the [`service` Module](https://github.com/splendo/kaluga/tree/master/service)
* Concurrent Collections (`com.splendo.kaluga.base.ConcurrentMutableList`) can be used instead of Stately
   * Create using `concurrentMutableListOf()`/`concurrentMutableMapOf()`/`concurrentMutableSetOf()`
* `KalugaDate.epoch` and `KalugaDate.now` now take a `Duration` as offset. Legacy offsetInMilliseconds can still be used but requires importing `com.splendo.kaluga.base.utils.DefaultKalugaDate.Companion.epoch` or `com.splendo.kaluga.base.utils.DefaultKalugaDate.Companion.now` explicitly

### Alerts
* `BaseAlertPresenter.Builder.buildAlert` now takes a closure of `Alert.Builder() -> Unit` instead of `AlertPresenter.Builder() -> Unit` 

### Architecture
* `LifecycleSubscribableMarker` has been renamed to `LifecycleSubscribable`
* `BaseLifecycleViewModel` exposes a list of `LifecycleSubscribable` via `activeLifecycleSubscribables`. To be used for Lifecycle binding instead of reflection (see also [Android Architecture](#architecture-1)). These can be added through the constructor or via `addLifecycleSubscribables()`
* `Navigator` may now throw a `NavigatorException` if navigation fails.
   * Use `navigateWithSuccess()` to catch the exception and get a success state instead. 
   * Use `navigateOrElse()` to catch the exception and provide a fallback.

### Beacons
* `Beacons` is now an interface. Use `DefaultBeacons` to get an implementation
* `BeaconInfo.seenMs()` has been deprecated in favour of `BeaconInfo.timeSinceLastSeen`

### Bluetooth
* `Bluetooth.Builder` has been replaced by `BaseBluetoothBuilder` 

### Date-Time
* `RecurringTimer.state` is now a `Flow` instead of a `StateFlow`. Use `RecurringTimer.currentState` to get the current state

### Date-Time Picker
* `BaseDateTimePickerPresenter.Builder.buildDatePicker` now takes a closure of `DateTimePicker.Builder() -> Unit` instead of `BaseDateTimePickerPresenter.Builder() -> Unit`

### HUD
* `BaseHUD.Builder.build` now takes a closure of `HudConfig.Builder() -> Unit` instead of `BaseHUD.Builder() -> Unit`

### Keyboard
* `BaseKeyboardManager` now needs to be provided a type of `FocusHandler` to handle focus events
* `FocusHandler` is now a common interface
> See [Android Keyboard](#keyboard-1) and [iOS Keyboard](#keyboard-2) on how to handle this per platform

### Links
* `Links` has been removed. Use a `LinksManager` instead
* `LinksManager` has been moved to `com.splendo.kaluga.links` and is now the primary access point of this library
   * Use `DefaultLinksManager` to get a default implementation
* `LinksHandler` has been moved to `com.splendo.kaluga.links.handler`

### Location
* `KnownLocation.time` now returns a `KalugaDate`.
* `Flow<Location>.known()` now returns a `Flow<KnownLocation?>` instead of `Flow<KnownLocation>` and can be provided a maxAge.
* `LocationStateRepo.Builder` has been removed. Use `BaseLocationStateRepoBuilder` instead

### Permissions
* `PermissionsBuilder` will throw `PermissionsBuilderError` when getting a `BasePermissionsBuilder` for a `Permission` if it has not been registered
* Only one `BasePermissionsBuilder` can be registered to `PermissionsBuilder` for a `Permission`. When attempting to register a different builder, `PermissionsBuilderError` will be thrown
   * Use `unregister` to remove the currently registered `BasePermissionsBuilder`, or `registerOrGet` to only register if no builder has been registered yet
* The same applies for `registerPermissionStateRepoBuilder`
* All `register<TYPE>Permission()` extensions can only be used once. Calling them twice will result in a `PermissionsBuilderError`
   * Use `register<TYPE>PermissionIfNotRegistered()` to only register a permission if it was not registered yet

### Resources
* `BackgroundStyle` has been renamed to `KalugaBackgroundStyle`
* `ButtonStyle` has been renamed to `KalugaButtonStyle`
* `Font` has been renamed to `KalugaFont`
* `Image` has been renamed to `KalugaImage`
* `TextAlignment` has been renamed to `KalugaTextAlignment`
* `TextStyle` has been renamed to `KalugaTextStyle`
* `KalugaImage.tinted() now returns the newly created `TintedImage`
   * See [Android Resources](#resources-1) and [iOS Resources](#resources-2) on how to render these

### Scientific
* `DimensionlessScientificValue` has been removed. To get `decimalFraction` of a `ScientificValue` with `PhysicalQuantity.Dimensionless`, import `com.splendo.kaluga.scientific.decimalFraction`

### System
* `Network` has been renamed to `NetworkConnectionType`
   * `NetworkConnectionType.Cellular` is now an object.
   * `NetworkConnectionType.Wifi` takes a `isExpensive` parameter
* `BaseNetworkManager` has been removed
* `NetworkManager` is now an interface that can be started/stopped using `startMonitoring`/`stopMonitoring`
   * A platform specific `DefaultNetworkManager` exists
* To monitor the `NetworkState` use a `BaseNetworkStateRepo`
* `NetworkStateRepo.Builder` has been removed. Use `BaseNetworkStateRepoBuilder` instead. 

## Android

### Architecture

### Architecture Compose

### Keyboard

### Keyboard Compose

### Resources

### Resources Compose

### Resources Data Binding

## iOS

### Keyboard

### Resources
