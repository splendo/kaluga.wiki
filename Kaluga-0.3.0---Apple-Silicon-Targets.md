# Intro
Since version `0.3.0` we have introduced the new apple silicon support which mean the way we are declaring iOS targets in `build.gradle` has changed along with Xcode framework setup. Following you'll find a guideline to how make your project compatible with this new version of Kaluga

# Guideline

## 1. build.gradle.kts
In this file we need to add the iOS arm64 simulator as a target.

### Code to be removed
```kotlin
...
var sdkName = System.getenv("SDK_NAME") ?: "iphonesimulator"
val isArm64 = sdkName.startsWith("iphoneos") // <-- from KMM generated project, but a bit suspect
val iosArchitecture = if (isArm64) { "Arm64" } else { "X64" }
...
extra["sdkName"] = sdkName
extra["isArm64"] = isArm64
extra["iosArchitecture"] = iosArchitecture
...
```

### Code to be replaced - Part 1
```koltin
ios(configure = target) 

or 

ios()
```
with 
```koltin
iosX64(configure = target)
iosArm64(configure = target)
iosSimulatorArm64(configure = target)

or

iosX64()
iosArm64()
iosSimulatorArm64()
```

### Code to be replaced - Part 2
```koltin
named("ios${iosArchitecture}Main") {
    kotlin.srcDirs("src/iosMain/kotlin")
}
named("ios${iosArchitecture}Test") {
    kotlin.srcDirs("src/iosTest/kotlin")
}

or

val iosMain by getting
val iosTest by getting
```

with 
```koltin
val iosX64Main by getting
val iosArm64Main by getting
val iosSimulatorArm64Main by getting
val iosMain by creating {
    dependsOn(commonMain)
    iosX64Main.dependsOn(this)
    iosArm64Main.dependsOn(this)
    iosSimulatorArm64Main.dependsOn(this)
}

val iosX64Test by getting
val iosArm64Test by getting
val iosSimulatorArm64Test by getting
val iosTest by creating {
    dependsOn(commonTest)
    iosX64Test.dependsOn(this)
    iosArm64Test.dependsOn(this)
    iosSimulatorArm64Test.dependsOn(this)
}
```

## 2. Xcode setup
### Code to be removed



