# Installation
1. Adding `DaggerHilt` dependency on root `build.gradle` file

```groovy
// build.gradle.kts (root)
buildscript {
	...
	dependencies {
		...
classpath("com.google.dagger:hilt-android-gradle-plugin:2.42")
	}
}
```

1. Adding `DaggerHilt` dependencies on androidApp `build.gradle` file 

```groovy
plugins {
  ...
	id("kotlin-kapt")
  id("dagger.hilt.android.plugin")
}
...
dependencies {
	val hiltVersion = "2.42"
	...
	implementation("com.google.dagger:hilt-android:$hiltVersion")
  kapt("com.google.dagger:hilt-android-compiler:$hiltVersion")
  kapt("androidx.hilt:hilt-compiler:1.0.0")
  implementation("androidx.hilt:hilt-navigation-compose:1.0.0")
}
```