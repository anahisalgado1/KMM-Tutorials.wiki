# Implementation
# Implementation

We will be working with the same Notes project.

1. We will create the shared implementation dependency injection. Let’s create a package on `commonMain` named di.

![Screenshot 2023-05-19 at 4.15.51.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d734509e-997e-424d-b397-8fd40dae2a27/Screenshot_2023-05-19_at_4.15.51.png)

1. Into this package, we’ll create our `commonModule`, which will bring all common modules.

```kotlin
// com/example/notes/di (commonMain)
// CommonModule.kt
val commonModule = module {
    single<NoteDataSource> {
        NoteDataSourceImpl(get())
    }
}
```

1. Also, we’ll create the `platformModule` contained into `di` package, which will provide us the capability to create instances for the different platforms. Should looks like that.

 

```kotlin
// com/example/notes/di (commonMain)
// PlatformModule.kt
expect fun platformModule(): Module
```

1. In this case, we need to implement the actual case for each platform:

> Android
> 

```kotlin
// com/example/notes/di (androidMain)
// PlatformModule.kt
actual fun platformModule(): Module = module {
    single { DataBaseDriverFactory(get()) }
}
```

> iOS
> 

```kotlin
// com/example/notes/di (iosMain)
// PlatformModule.kt
actual fun platformModule(): Module = module {
    single { DataBaseDriverFactory() }
}
```

1. Once we defined our modules, we’ll create the initializer to launch the injector and consume the instances contained in it. We’ll name it `Koin`.

```kotlin
// com/example/notes/di (commonMain)
// Koin.kt

// this will be the initializer for android
fun initKoin(appDeclaration: KoinAppDeclaration = {}) =
    startKoin {
        appDeclaration()
        modules(
            platformModule(),
            commonModule
        )
    }

// this will be the initializer for iOS
fun initKoin() = initKoin {}
```

1. Given we created the modules and their initializer, we can call them from their respective platform.

### Android

> **`NOTE`**: All the following steps that we will follow need to be applied on `androidApp` folder.
> 
1. We need to create a class extended from `Application` class, and call the Koin initializer from the onCreate method.

```kotlin
// NoteApp.kt
class NoteApp: Application() {
	override fun onCreate() {
		super.onCreate()
		initKoin {
			androidContext(this@NoteApp) // provides app context
			androidLogger()
			modules(androidModule) // add new dependencies only for android
		}
	}
}
```

1. We need to call the `NoteApp` class from the `AndroidManifest` file.

```xml
<!-- AndroidManifest.xml -->
<application
	android:name=".NoteApp"
	...
	>
	  ...
</application>
```

1. Now we can call the view model from our views as following.

```kotlin
@Composable
fun NoteListScreen(
    viewModel: NoteListViewModel = getViewModel()
) { }
```

### iOS

For iOS works a little different, since we need to create a helper to get the injected instances.

1. Let’s create the helper into `di` package.

```kotlin
// com/example/notes/di (iosMain)
// KoinHelper.kt
class KoinHelper: KoinComponent {
    val noteDataSource: NoteDataSource by inject()
}
```

> `**NOTE**`: The following steps must to be applied into `iosMain`.
> 
1. We need to call the initializer from the iOS `App`, which it’s the same what we created in the step `5`.

```swift
// iOSApp.swift
@main
struct iOSApp: App {   
    init() {
        KoinKt.doInitKoin()
    }
}
```

1. Now we can get the instances from the Helper what we created previously.