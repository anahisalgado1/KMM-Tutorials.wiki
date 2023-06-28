# Interoperability (iOS)

Primero necesitamos crear nuestra librería para iOS a través de una librería framework.

Para ello, requerimos ir a File → New → Project… → Framework

Crearemos un archivo de ejemplo dentro del primer grupo del proyecto que en este caso se llama CodeGenerator.

```kotlin
// CodeGenerator.swift
import Foundation

@objc public class CodeGenerator: NSObject {
    @objc public func generate() -> String {
        return UUID().uuidString
    }
}
```

Es importante tener en cuenta que debemos anotar las clases y funciones que queramos consumir desde kotlin.

Una vez que nuestra librería está lista, seleccionaremos el proyecto raíz.

![root_project](https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/5f770b19-7a2a-48e0-abf8-d364b85c4049)

En la sección targets seleccionamos el nombre de nuestro proyecto.

![project_target](https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/d4da9f74-6a56-4371-9f6e-94b0992e1ddf)

Y nos dirigiremos a la pestaña `Build Phases` para buscar la sección `Run Script`.

![build-phases_tab](https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/4da30cff-0f68-4e93-ae0c-7e8e7711267c)

![run-script_section](https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/910f73f4-cac5-426f-8a53-43302cef7c38)


Ahí, agregaremos el script que nos ayudará a generar el archivo compilado de nuestro proyecto dentro del proyecto de android para ser consumido.

Este script es el encargado de exportar nuestra librería en la carpeta de nuestro proyecto Android en una carpeta con el nombre de la misma.

```kotlin
targetDir=${BUILT_PRODUCTS_DIR}/include/${PRODUCT_MODULE_NAME}/
variant=${CONFIGURATION_BUILD_DIR##*/}
androidDir=/Users/christian.tamariz/workspace/Android/Legacy/CodeGneratorAp/CodeGenerator/build/$variant
mkdir -p $targetDir
mkdir -p $androidDir
cp -r $targetDir $androidDir
```

Una vez que agregamos el script, nos generará el código requerido en el proyecto para poder consumirlo, antes de consumirlo, necesitamos definir en gradle cómo va a hacerlo.

```kotlin
// build.gradle.kts (:shared)
kotlin {
    android { ... }
	
    listOf(
        iosX64(),
        iosArm64(),
        iosSimulatorArm64()
    ).forEach {
        it.compilations.getByName("main") {
            cinterops.create("CodeGenerator") {
                includeDirs.headerFilterOnly(
                    "$rootDir/CodeGenerator"
                )
            }
        }
    }
}
```

Ahora necesitamos generar las configuraciones desde el proyecto de KMM para darle la capacidad de leer el framework generado. El archivo debe tener la extensión `.def` y deber estar localizado dentro del modulo shared de la siguiente manera.

```kotlin
// CodeGenerator.def  /shared/nativeInterop/cinterop
package = platform.codegenerator // esta linea esta encargada de definir el package
															// con el que vamos a llamar a nuestra librería
language = Objective-C  // en la documentación precisa que agreguemoes esta linea para definir que hará uso de lenguaje
headers = CodeGenerator/CodeGenerator-Swift.h // definimos de donde recolectará el código
headerFilter = CodeGenerator/*

// bajo analisis
libraryPaths.ios_x64 = CodeGenerator/build/Debug-iphonesimulator
// bajo analisis
libraryPaths.ios_arm64 = CodeGenerator/build/Debug-iphoneos

// bajo analisis
linkerOpts = -L/usr/lib/swift
// bajo analisis
linkerOpts.ios_x64 = -ios_simulator_version_min 13.0.0 -L/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift/iphonesimulator/
// bajo analisis
linkerOpts.ios_arm64 = -iphoneos_version_min 13.0.0 -L/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift/iphoneos/
```

Una vez que realizamos estos pasos, podemos sincronizar el proyecto y construirlo para poder hacer uso del código nativo.

Para el ejemplo usaremos actual y expect, dado que la implementación realizada en swift también fue generada en kotlin en otra librería por aparte.

Iremos al modulo `commonMain` y dentro de él generaremos una clase que para efectos prácticos llamaremos CodeGenerator como la clase de swift.

```kotlin
// CodeGenerator.kt (commonMain)
expect class CodeGenerator {
  fun generate(): String
}
```

Esta clase esperará un método que implemente el método de nuestra clase de swift, que generaremos en el módulo `iosMain`     

```kotlin
//CodeGenerator.kt (iosMain)
import platform.codegenerator.CodeGenerator

actual class CodeGenerator {
  actual fun generate(): String = CodeGenerator().generate()
}
```

Como podemos apreciar, mandamos a llamar a nuestra implementación swift a través del nombre de paquete que definimos en el archivo `.def`.

Esto sería por el momento todo para consumir una librería nativa de swift con KMM. 

