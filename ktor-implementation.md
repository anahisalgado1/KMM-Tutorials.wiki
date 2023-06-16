# Shared code﻿

To update code shared between Android and iOS, open the `shared/src/commonMain/kotlin/com/example/kmmktor/Greeting.kt` file and add the following code to the Greeting class:

``` kotlin
package com.example.kmmktor

import io.ktor.client.*
import io.ktor.client.request.*
import io.ktor.client.statement.*

class Greeting {
    private val client = HttpClient()

    suspend fun greeting(): String {
        val response = client.get("https://ktor.io/docs/")
        return response.bodyAsText()
    }
}
```
To create the HTTP client, the HttpClient constructor is called.

The suspending greeting function is used to make a [request](https://ktor.io/docs/request.html) and receive the body of a [response](https://ktor.io/docs/response.html) as a string value.


## Android code

To call the suspending greeting function from the Android code, we'll be using [rememberCoroutineScope](https://developer.android.com/reference/kotlin/androidx/compose/runtime/package-summary#rememberCoroutineScope(kotlin.Function0)).

Open the `androidApp/src/main/java/com/example/kmmktor/android/MainActivity.kt` file and update MainActivity code as follows:

```kotlin
import androidx.compose.runtime.*
import kotlinx.coroutines.launch

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyApplicationTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colors.background
                ) {
                    val scope = rememberCoroutineScope()
                    var text by remember { mutableStateOf("Loading") }
                    LaunchedEffect(true) {
                        scope.launch {
                            text = try {
                                Greeting().greeting()
                            } catch (e: Exception) {
                                e.localizedMessage ?: "error"
                            }
                        }
                    }
                    GreetingView(text)
                }
            }
        }
    }
}
```
Inside the created scope, we can call the shared greeting function and handle possible exceptions.

## iOS code﻿

1. Open the iosApp/iosApp/iOSApp.swift file and update the entry point for the application:

```swift
import SwiftUI

@main
struct iOSApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView(viewModel: ContentView.ViewModel())
        }
    }
}
```
2. Open the iosApp/iosApp/ContentView.swift file and update ContentView code in the following way:

```swift
import SwiftUI
import shared

struct ContentView: View {
    @ObservedObject private(set) var viewModel: ViewModel

    var body: some View {
        Text(viewModel.text)
    }
}

extension ContentView {
    class ViewModel: ObservableObject {
        @Published var text = "Loading..."
        init() {
            Greeting().greeting { greeting, error in
                DispatchQueue.main.async {
                    if let greeting = greeting {
                        self.text = greeting
                    } else {
                        self.text = error?.localizedDescription ?? "error"
                    }
                }
            }
        }
    }
}
```

On iOS, the greeting suspending function is available as a function with a callback.

## Enable internet access on Android﻿

The final thing we need to do is to enable internet access for the Android application. Open the androidApp/src/main/AndroidManifest.xml file and enable the required permission using the uses-permission element:

```kotlin
<manifest>
    <uses-permission android:name="android.permission.INTERNET" />
    <application>
        ...
    </application>
</manifest>
```

<img width="400" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/135181074/bf27d97c-f1f2-449c-b6c2-006e27fa24fb"> 
<img width="350" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/135181074/3c936446-3ea9-48f3-87eb-a067a93e517b">  

