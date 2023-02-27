# Migrating to Kaluga 1.0
This is an overview of all the breaking changes made in Kaluga 1.0.0

## Common Code
Kaluga 1.0.0 moves to Kotlin 1.8 and enables the new memory model.
* Migrate from Coroutines `native-mt` dependencies to regular Coroutines dependencies
* Dependencies to `Stately` have been removed. For Atomicity use [AtomicFU](https://github.com/Kotlin/kotlinx-atomicfu)
* Remove all `freeze()` calls as they no longer work.

## Base
* `TimeZone` has been renamed to `KalugaTimeZone`
* `Locale` has been renamed to `KalugaLocale`
* `ServiceMonitor` has been moved to the [`service` Module](https://github.com/splendo/kaluga/tree/master/service)
* Concurrent Collections (`com.splendo.kaluga.base.ConcurrentMutableList`) can be used instead of Stately 

### Alerts

### Architecture

## Android

### Architecture Compose

### Keyboard Compose

### Resources Compose

## iOS
