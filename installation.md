# Setting up Kotlin Multi Platform
## Essentials

### 1. Brew

1. Check if brew is installed in your Mac.
2. If it is not, install brew according the following: https://brew.sh/
3. If it is installed, proceed with the next step.

### 2. Kdoctor

In terminal, run the following commands:

1. `brew install kdoctor`
2. `kdoctor`
    - If the environment diagnosis shows some missing component, make sure to install/add/set it properly.
    - If the environment diagnosis is ok, continue with next steps.

### 3. CocoaPods

To install `Cocoapods` we need install `Ruby` earlier. Exists tree ways to install Ruby which are defined into native cocoads [docs](https://kotlinlang.org/docs/native-cocoapods.html#9d79b644). We recommend the first way which is `RVM` via, since you will not have any known error like incompatibility versions.

### 4. JDK

First, you need to install Java 11, if you haven’t installed, [how's do it](https://medium.com/@kirebyte/using-homebrew-to-install-java-jdk11-on-macos-2021-4a90aa276f1c).

Then, set your JAVA_HOME variable, check if is available using `echo $JAVA_HOME`

If you get an empty result, you’ll need to set your environment variable, [how's do it](https://mkyong.com/java/how-to-set-java_home-environment-variable-on-mac-os-x/).

## Android Studio

1. Install Android Studio, [how's do it](https://developer.android.com/studio?gclid=CjwKCAjwsvujBhAXEiwA_UXnAIgYH2LYOI06F7yPMLe6iySl43s9UwZYs-13hUcAO_1uvsLLvPlUJxoCOXUQAvD_BwE&gclsrc=aw.ds).
2. Install KMM plugin, [how's do it](https://www.notion.so/Installation-41666531f53648d4ba331676e5c9aff0?pvs=21).

## Xcode

1. Install Xcode from App Store
2. Accept the license and Open it

## KMM Android Studio Plugin

You can install it from Android Studio start page on the left panel, select `Plugins`, or from an opened project you can press `Command+,` and select plugins from the left panel, then tap `Kotlin Multiplatform` into the search bar, and you’ll see the following plugin, press `Install`.
| Start page | Project settings |
| ---      | ---      |
| <img width="400" height="326" alt="Screenshot 2023-06-06 at 12 57 51" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/4a5eca82-b61a-411a-b743-53dceaf1be3f"> | <img width="492" height="356" alt="Screenshot 2023-06-06 at 13 03 19" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/66616bd5-ff21-4054-ae66-af6dac604a43"> |




- Preparación de Entorno de Desarrollo
  - Ruby 
  - xcode
  - errores

- KMM 
  - Estructura del pryecto
  - Librerías
  - Gradle
  - Abrir el proyecto en Xcode

- Proyecto Notas
  - Poner como subtemas lo demás

- Proyecto Recetas
  - States
  - Use cases
  - Reposiroty
  - Ktor new way -- Andres



