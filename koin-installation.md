# Installation
1. Let’s start creating a [[dependencies module](https://www.notion.so/Global-Gradle-variables-b0cbbfa5aff04d148ee1d95cd01f92a3?pvs=21)](https://www.notion.so/Global-Gradle-variables-b0cbbfa5aff04d148ee1d95cd01f92a3?pvs=21) to reuse all common libraries and versions of them with the following content.

```kotlin
// Dependencies.kt
object Versions {
    const val koin = "3.2.0"
}

object Deps {

    object Koin {
        const val core = "io.insert-koin:koin-core:${Versions.koin}"
        const val test = "io.insert-koin:koin-test:${Versions.koin}"
        const val android = "io.insert-koin:koin-android:${Versions.koin}"
				// androidCompose dependency help us to get di instances from Composable views
        const val androidCompose = "io.insert-koin:koin-androidx-compose:${Versions.koin}"
    }

}
```

1. On the shared `build.gradle` file we will to add the following dependencies into commonMain `sourceSet`.

```kotlin
// build.gradle.kts (shared)
plugins {
    ...
}

kotlin {
    ...
    sourceSets {
        val commonMain by getting {
            dependencies {
                with(Deps.Koin) {
                    api(core)
                    api(test)
                }
            }
        }
        ...
    }
}

android {
    ...
}
```

1. Into the android `build.gradle` file, we’ll define these dependencies.

```kotlin
// build.gradle.kts (androidApp)
plugins {
	...
}

android {
    ...
}

dependencies {
    ...
    with(Deps.Koin) {
        implementation(core)
        implementation(android)
        implementation(androidCompose)
    }
}
```

1. Let’s sync gradle.