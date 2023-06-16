# Configure build scripts

## Update Kotlin Gradle plugins

Open the `build.gradle.kts` file and update versions of Kotlin Gradle plugins to the latest:

```groovy
plugins {
    kotlin("android").version("1.8.0").apply(false)
    kotlin("multiplatform").version("1.8.0").apply(false)
}
```

## Add Ktor dependencies

To use the Ktor HTTP client in your project, you need to add at least two dependencies: a client dependency and an engine dependency. Open the shared/build.gradle.kts file and follow the steps below:

1. Specify the Ktor version inside sourceSets:

```groovy
sourceSets {
    val ktorVersion = "2.3.1"
}
```

2. To use the Ktor client in common code, add the dependency to ktor-client-core to the commonMain source set:

```groovy
val commonMain by getting {
    dependencies {
        implementation("io.ktor:ktor-client-core:$ktorVersion")
    }
}
```

3. Add an [engine dependency](https://ktor.io/docs/http-client-engines.html) for the required platform to the corresponding source set:

For Android, add the ktor-client-okhttp dependency to the androidMain source set:

```groovy
val androidMain by getting {
    dependencies {
        implementation("io.ktor:ktor-client-okhttp:$ktorVersion")
    }
}
```

For iOS, add the ktor-client-darwin dependency to iosMain:

```groovy
val androidMain by getting {
val iosMain by creating {
    dependsOn(commonMain)
    iosX64Main.dependsOn(this)
    iosArm64Main.dependsOn(this)
    iosSimulatorArm64Main.dependsOn(this)
    dependencies {
        implementation("io.ktor:ktor-client-darwin:$ktorVersion")
    }
}
```

## Add coroutines﻿

To add kotlinx.coroutines to your project, specify a dependency in the common source set. To do so, add the kotlinx-coroutines-core to the build.gradle.kts file of the shared module:


```groovy
val commonMain by getting {
    dependencies {
        implementation("io.ktor:ktor-client-core:$ktorVersion")
        implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.6.4")
    }
}
```
Then, open the androidApp/build.gradle.kts and add the kotlinx-coroutines-android dependency:

```groovy
dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.6.4")
}
```

This allows us to use coroutines in [Android code](https://ktor.io/docs/getting-started-ktor-client-multiplatform-mobile.html#android-activity).

Click Sync Now in the top right corner of the `gradle.properties` file to install the added dependencies.