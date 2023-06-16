# Platforms Supported

<img width="958" alt="Screenshot 2023-06-15 at 23 15 52" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/109400271/0dd28237-64b1-4149-96d3-5216bb07144d">


- [Official Site](https://www.jetbrains.com/lp/compose-multiplatform/)

## Goals of Compose Multiplatform:
- Reuse Android UI skills for other platforms
- Using a single language means that every developer can make a feature from start to finish without switching contexts. 

## Setup
Once you already have created a KMM Project, you can visit the KMM project creation

You will edit the following files in its respective module
<img width="758" alt="Screenshot 2023-06-15 at 22 54 11" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/109400271/a3a5838f-6d4f-4a6e-a7f4-3e895ea8ad77">

### build.gradle.kts [Root file]

<img width="958" alt="Screenshot 2023-06-15 at 22 58 40" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/109400271/5585b3fc-05f4-474f-a371-a80b3e434209">

```kotlin
plugins {
    ...
    id("org.jetbrains.compose").apply(false)
    ...
}
```

```kotlin
allprojects {
    repositories {
        ...
        maven("https://maven.pkg.jetbrains.space/public/p/compose/dev")
    }
}
```

### gradle.properties
<img width="958" alt="Screenshot 2023-06-15 at 23 04 23" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/109400271/70475a45-c87f-4442-ae58-a8dd7cf8c9c7">

```kotlin
#Compose
org.jetbrains.compose.experimental.uikit.enabled=true
kotlin.native.cacheKind=none

#Versions
kotlin.version=1.8.10
agp.version=7.4.2
compose.version=1.4.0
```

### settings.gradle.kts
<img width="958" alt="Screenshot 2023-06-15 at 23 06 34" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/109400271/be351c69-6d85-4e05-83d1-15f1581c2fc8">

```kotlin
pluginManagement {
    repositories {
        ...
        maven("https://maven.pkg.jetbrains.space/public/p/compose/dev")
    }

    plugins {
        val kotlinVersion = extra["kotlin.version"] as String
        val agpVersion = extra["agp.version"] as String
        val composeVersion = extra["compose.version"] as String

        kotlin("jvm").version(kotlinVersion)
        kotlin("multiplatform").version(kotlinVersion)
        kotlin("android").version(kotlinVersion)

        id("com.android.application").version(agpVersion)
        id("com.android.library").version(agpVersion)

        id("org.jetbrains.compose").version(composeVersion)
    }
}
```

### build.gradle.kts [Shared module]

<img width="958" alt="Screenshot 2023-06-15 at 23 09 51" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/109400271/919292f0-b816-4ac0-98ec-7e2ef060d8cc">
<img width="958" alt="Screenshot 2023-06-15 at 23 10 29" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/109400271/e38c4701-92a3-468a-a779-64225362e538">
<img width="958" alt="Screenshot 2023-06-15 at 23 10 56" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/109400271/39f64de4-64c4-4b3f-b8e7-84738ddf3948">


```kotlin
plugins {
    ...
    id("org.jetbrains.compose")
}

kotlin {
    cocoapods {
        ...
        framework {
            ...
            isStatic = true
        }
        extraSpecAttributes["resources"] = "['src/commonMain/resources/**', 'src/iosMain/resources/**']"
    }

    sourceSets {
        val commonMain by getting {
            dependencies {
                ...
                implementation(compose.runtime)
                implementation(compose.foundation)
                implementation(compose.material)
                @OptIn(org.jetbrains.compose.ExperimentalComposeLibrary::class)
                implementation(compose.components.resources)
            }
        }
}

android {
    ...

    sourceSets["main"].manifest.srcFile("src/androidMain/AndroidManifest.xml")
    sourceSets["main"].res.srcDirs("src/androidMain/res")
    sourceSets["main"].resources.srcDirs("src/commonMain/resources")

    ...
}
```


