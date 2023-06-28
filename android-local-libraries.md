# Local libraries

Una librería o artefacto en Android, es básicamente un conjunto de funciones y/o librerías que contiene también características de Android como activities, fragments, styles, etc, encapsuladas en un archivo AAR(Android Archive), que cumplen con un propósito específico y que podemos usar desde otro módulo o proyecto haciendo referencia a él a través de gradle.

Podemos crear estos módulos de manera local y remota a través de un publicador de paquetes.

Hay tres cosas importantes para evaluar la calidad del módulo:

- cohesión: cómo definimos las responsabilidades para el módulo, ejemplo, separar lógica de negocio con vistas por módulo
- acoplamiento: mantener los módulos como cajas negras, para no generar dependencias redundantes o dependencias transitivas
- granularidad: se basa en segregar el modulo si hay fragmentos del modulo que no se utilizan en conjunto, separarlos en uno por aparte.

Debemos agregar el plugin de maven en nuestro archivo gradle del módulo:

```groovy
// build.gradle (:mylibrary)
plugins {
    ...
    id 'maven-publish'
}
```

```groovy
// build.gradle (:mylibrary)
plugins {
    ...
}
dependencies {
    ...
}

publishing {
    publications {
        release(MavenPublication) {
            groupId = 'com.my-company'
            artifactId = 'my-library'
            version = '1.0'

            afterEvaluate {
                from components.release
            }
        }
     }
}
```

Revisaremos si tenemos instalado maven para que sea capaz de ejecutar el script `publishing` que añadimos a nuestro archivo gradle. Hecho esto iremos a la sección de `gradle` en el panel derecho de Android Studio, buscaremos el nombre de nuestro módulo y lo desplegamos en publishing → publishToMavenLocal y damos doble clic para que genere nuestra librería local como lo especificamos.

Una vez que haya terminado de ejecutarse el script, podremos validar que nuestra librería fue creada en el directorio `.m2/repository/`, el folder que lo contendrá, será el mismo que tiene como `grouId` dentro del script publishing de gradle. En nuestro caso sería: `.m2/repository/com/my-company/my-library/1.0`

Una vez hecho esto, podremos acceder a nuestra librería configurando en el proyecto que queramos hacer uso de ésta con lo siguiente.

Dentro del archivo settings.gradle o settings.gradle.kts, agregaremos mavenLocal() para así acceder a nuestra librería generada como en el siguiente código.

```kotlin
// settings.gradle.kts
pluginManagement { ... }

dependencyResolutionManagement {
    repositories {
        mavenLocal()
        ...
    }
}
```

Para finalizar sincronizamos el proyecto y vamos al archivo gradle de nuestro proyecto donde queremos hacer uso de la librería.

```kotlin
// build.gradle.kts (MyApp)
...
dependencies {
    implementation("com.my-company:my-library:1.0")
}
```

Sincronizamos el proyecto, y así, podemos ya hacer uso de nuestra librería generada.
