# Redeclaration: AppDatabase error 
library sqldelight

When we get the Redeclaration: AppDatabase error it is possible that the error comes from the compatibility libraries. The sqldelight 1.5.4 had a compatibility issue with Kotlin 1.8 so we can use sqldelight 1.5.5

dependencies

**commonMain**

 `implementation("com.squareup.sqldelight:runtime:$sqldelightVersion")`

**androidMain**

 `implementation("com.squareup.sqldelight:android-driver:$sqldelightVersion")`

**iosMain**

`implementation("com.squareup.sqldelight:native-driver:$sqldelightVersion")`

**Gradle**

`classpath("com.squareup.sqldelight:gradle-plugin:$sqldelightVersion")`
