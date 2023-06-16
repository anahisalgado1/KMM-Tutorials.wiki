# KMM

Kotlin MultiPlatform Mobile, a diferencia de frameworks como Flutter o ReactNative, no está enfocada en el desarrollo de la UI compartida, más bien, sus esfuerzos están centralizados en permitir que la capa de `lógica de negocio` y de `datos` de nuestras aplicaciones sea compartida entre las diferentes plataformas empleando `clean arquitecture`, y por separado definir la UI para cada una de éstas.

<img width="648" height="364" alt="Screenshot 2023-06-06 at 12 57 51" src="https://github.com/anahisalgado1/KMM-Tutorials/blob/main/images/kmm-1.png">
<br /><br />
Esto ahorra mucho tiempo de desarrollo y entendimiento del proyecto, dado que se tiene el mismo core de desarrolladores para la capa lógica de la aplicación y se tiene a especialistas de UI de cada plataforma, dado que la experiencia de UI es diferente para cada plataforma.

Una de las ventajas más grandes de KMM es que no es un framework, es decir, que no necesitas migrar toda tu aplicación ya existente a un nuevo entorno, en cambio, puedes ir agregando capas gradualmente para convertirlo de un proyecto normal de android a uno con KMM.

Actualmente cuenta con soporte para Android, iOS, MacOS, TvOS, Windows, Linux y WebAssembly. 

### ¿Cómo funciona?

El compilador de Kotlin convierte el código de Kotlin en un IR (Intermediate Representation). Esto quiere decir que el código es convertido a un código nativo que es `machine-executable` (Ejecutable para la Máquina) en cuestión, o bien, que se genera código Java Bytecode para Android  y para iOS a Assembly.

Entonces, lo único que necesitamos para desarrollar apps con KMM es necesario utilizar librerías que son 100% Kotlin, aquí un [listado de librerías](https://github.com/AAkira/Kotlin-Multiplatform-Libraries) que son compatibles con KMM.

<img width="400" src="https://github.com/anahisalgado1/KMM-Tutorials/blob/main/images/kmm-2.png">


### Estructura KMM

Cuando generamos una aplicación Kotlin Multiplatform nos genera una estructura la cual contiene dos modulos los cuales son androidApp el cual es la aplicación Android, el modulo shared que será utlizado por ambas plataformas y una carpeta llamada iosApp, la cual contiene una aplicación pura de iOS. La estructura del proyecto se vería así.

```kotlin
MyKmmProject
  |- androidApp
    |- shared
      |- androidMain
      |- commonMain
      |- iosMain
    |- iosApp
```

<img width="400" src="https://github.com/anahisalgado1/KMM-Tutorials/blob/main/images/kmm-3.png">


### androidApp

Es un modulo que contiene una aplicación Android, en la cual podemos generar nuestra capa de presentación y quien aprovechará la implementación compartida dentro de la carpeta `shared`.

### iosApp

Es una carpeta que contiene una aplicación nativa de iOS, de la misma manera que lo hace la aplicación de android, podrá hacer uso de la librería shared generada por el compilador de Kotlin.

### Modulo shared

Como podemos apreciar en el árbol de carpetas del proyecto KMM, el modulo shared tiene tres módulos en su interior, estos nos proporcionan la capacidad de generar código compartido y específico para las diferentes plataformas.

- commonMain: nos proporciona un espacio para definir código que va a ser utilizado por ambas plataformas sin tener una definición específica extra.
- androidMain: nos permite definir implementaciones específicamente para Android.
- iosMain: nos permite definir implementaciones específicamente para iOS.

El modulo shared tiene su propio archivo `build.gradle.kts`, en el cual se definen las dependencias que se utilizarán de manera compartida para ambas plataformas.

Dentro de nuestro modulo commonMain podremos definir nuestra estructura de proyecto como lo haríamos regularmente en un proyecto android como se muestra a continuación.

```
|- src
  |- androidMain
  |- commonMain
    |- kotlin
      |- data
      |- domain
  |- iosMain
  |- build.gradle.kts
```

### Archivo build gradle del modulo shared

Este archivo gradle, es el encargado de manejar las dependencias del proyecto, ya sean compartidas o específicas para cada plataforma.

```kotlin
sourceSets {
  val commonMain by getting {
    dependencies { }
  }
  val androidMain by getting {
    dependencies { }
  }
  val iosMain by creating {
    dependencies { }
    dependsOn(commonMain)
  }
}
```

### Expect y Actual

Existen dos nuevas palabras reservadas en Kotlin para poder unir las implementaciones específicas de cada plataforma a través de abstracciones las cuales son `expect` y `actual`, las cuales nos permiten definir una abstracción y crear la implementación para iOS y Android, esto le indica al compilador cual implementación debe tomar respectivamente.

- expect: permite declarar la abstracción que esperamos.
- actual: define la implementación de dicha abstracción en cada una de las plataformas

<img width="500" src="https://github.com/anahisalgado1/KMM-Tutorials/blob/main/images/kmm-4.png">

Por ejemplo:

```kotlin
//commonMain/kotlin/util/Utils.kt

expect fun getUuid(): String
```

La abstracción definida espera como implementación un metodo que devuelva un UUID de tipo String, ya que para lograrlo se requiere una implementación diferente en cada plataforma debemos emplear dicha abstracción.

**Nota:** La implementación debe localizarse en el mismo namespace, debe tener el mismo nombre tanto de archivo como de función/clase y devolver el mismo tipo de dato.

> Android
> 

```kotlin
//androidMain/kotlin/util/Utils.kt
import java.util.*

actual fun getUuid() = UUID.randomUUID().toString()
```

> iOS
> 

```kotlin
//iosMain/kotlin/util/Utils.kt
import platform.Foundation.NSUUID

actual fun getUuid(): String = NSUUID().UUIDString()
```