# Platforms Supported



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
}```
