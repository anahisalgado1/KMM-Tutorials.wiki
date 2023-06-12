# Notes (Project)

Este es un proyecto muestra de Kotlin Multiplatform basado en el tutorial de Phillip Lackner, existen varias diferencias en cuanto a su implementación como el uso de Koin en lugar de DaggerHilt, para lograr reutilizar la mayor cantidad de código del módulo compartido, dado que, DaggerHilt es una librería android, es decir, no es 100% Kotlin y eso impide que la podamos reutilizar a través del módulo compartido.

Como primer paso, se generó la implementación de UI tanto para Android como para iOS, posterior a ello la implementación de la capa de data y dominio tuvieron lugar, una vez ejecutados los anteriores pasos, se agregó la implementación de inyección de dependencias y se corrigieron algunas inconsistencias menores.

El proyecto completo se puede ver en el repo de ClearNotes, en el cual las fases antes descritas se guardaron en forma de commit para lograr entender cada paso del proceso.

| Android | iOS |
| ---      | ---      |
| <img width="293" height="633" alt="android_initial" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/712227b9-af0f-4627-98a6-af0248be75dc"> | <img width="293" height="633" alt="ios_initial" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/3d5a7c8e-b656-46c9-a0d2-a63ac07be05a"> |


El estado inicial de ambas aplicaciones, es cuando no existe ninguna nota guardada, podemos notar que solo visualizamos un mensaje el cual nos lo indica.

| Android | iOS |
| ---      | ---      |
| <img width="293" height="633" alt="android_edition" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/66cea76a-0eb9-4f75-9d86-467af8b90800"> | <img width="293" height="633" alt="iod_edition" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/f2ea0f42-9971-423e-b32d-d656786451b9"> |


Como siguiente estado, es el generado por el evento del botón “+” o agregar, el cual nos envía a la pantalla de detalle o formulario de la nota.

| Android | iOS |
| ---      | ---      |
| <img width="293" height="633" alt="android_final" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/c3783936-3493-438f-beba-76e7829bb5f1"> | <img width="293" height="633" alt="ios_final" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/a52c0adc-4aa9-439a-a428-842506bd3cd4"> |

Una vez que hayamos guardado la nota, podremos verla en la pantalla principal, y ahí podremos borrar cualquier nota presionando el botón “x” o eliminar, o bien, podremos modificar la nota dandole un click, esto nos mostrará la pantalla de edición.
