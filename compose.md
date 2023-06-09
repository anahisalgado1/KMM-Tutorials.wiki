# Compose


Jetpack Compose es un kit de herramientas para UI declarativo para Android que promete escribir menos código y mantener todas las bondades de una vista personalizada. Con anterioridad, se utilizaba XML y Kotlin para definir una vista personalizada o hecha a la medida y esto hacía que el crear dichas vistas tuviera un alto grado de complejidad y mantenimiento.

### Sistema de Compose

El sistema de compose se divide en tres partes, las cuales son:

1. Compiler (Compilador): el cual genera el código necesario para que compose funcione en tiempo de compilación.
2. Runtime (Entorno de ejecución): genera y mantiene el árbol de  elementos de composición y define qué y cuando se tiene que actualizar.
3. UI library: es quien decide cómo se debe interpretar el árbol de elementos generado por el Runtime.

### Paradigma declarativo de programación

En los últimos años dentro de la industria se comenzó a utilizar el model de UI declarativa, en frameworks como Flutter o ReactNative, los cuales permiten crear una interfaz gráfica de una manera rápida, clara y sencilla que permite tener una mayor agilidad en el momento de desarrollar una app.

La UI declarativa propone que las vistas no sean como tal un objeto, más bien, una vista sin estado y ésta se actualiza solo sí su estado cambia a través de sus atributos y es actualizada a través de la recomposición.

### Recomposición

En el modelo de UI imperativa, para actualizar la vista, debemos cambiar las propiedades a través de un setter para actualizar su estado interno. Con Compose solo tenemos que actualizar el valor de sus atributos y esto provocará que la vista disparé la recomposición, esto quiere decir que se llamará nuevamente a la composición que hará que se dibuje nuevamente la vista con los nuevos valores sin forzar a que se actualicen las demás vistas que no tuvieron cambios.

### State

El compose no podemos mantener el valor de un objeto a menos que se lo indiquemos a través de remember, esto le indicará a Compose que vamos a mantener el valor a través de la recomposición y podemos indicarlo de tres maneras:

```kotlin
val state = remember { mutableStateOf(initialValue) }
val state by remember { mutableStateOf(initialValue) }
val (value, setValue) = remember { mutableStateOf(initialValue) }
```

En Compose, no existe el concepto estrictamente llamado Stateful o Stateless, más bien, cualquier vista que utiliza `remember` para mantener internamente el estado de un objeto lo convierte en automático en una vista `State Holder` (Stateful), aquella que solo recibe parámetros y devuelve eventos es una vista `State Hoisting` (Stateless).

### Estado a través de activities y rotaciones

Cuando requerimos que nuestro composable mantenga el estado cuando la pantalla rota o incluso cuando cambiamos de activity, podemos usar `rememberSaveable` para mantener el valor que requerimos.

```kotlin
@Composable
fun StateHolderView() {
    var counter = rememberSaveable { mutableStateOf(0) }
    ...
}
```

### State Holder

En esta vista actuará la recomposición cuando el valor `counter` se actualicé y únicamente se dibujará de nuevo el elemento `Text` y cualquier otro elemento que disponga de ese mismo valor.

```kotlin
@Composable
fun StateHolderView() {
    var counter by remember { mutableStateOf(0) }
    Column(modifier = Modifier
        .background(Color.White)
        .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "$counter")
        Button(onClick = { counter++ }) {
            Text(text = "add")
        }
    }
}
```

### State hoisting

En este caso, la recomposición tendría lugar, solo si el parámetro `title` cambiara de valor.

```kotlin
@Composable
fun StateHoistingView(title: String, onClick: () -> Unit) {
    Button(onClick = onClick) {
        Text(text = title)
    }
}
```

### Comparación

Anteriormente, crear una vista personalizada requería de dos partes, el XML que definía cómo se debía mostrarse la vista, y una clase, la cual le daba interacción.

```xml
<androidx.appcompat.widget.LinearLayoutCompat
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp"
    android:orientation="vertical"
    >

    <FrameLayout
        android:id="@+id/color_box"
        android:layout_width="match_parent"
        android:layout_height="400dp"
        android:background="@android:color/holo_red_dark"
        />

    <com.google.android.material.button.MaterialButton
        android:id="@+id/btn_update"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginVertical="16dp"
        android:layout_gravity="center"
        android:text="Update color"/>

</androidx.appcompat.widget.LinearLayoutCompat>
```

Y el código Kotlin sería como el siguiente.

```kotlin
class Chooser(
    context: Context,
    attrs: AttributeSet
) : LinearLayout(context, attrs) {

    private val colors = arrayOf(Color.RED, Color.BLUE, Color.GREEN)

    init {
        LayoutInflater.from(context).inflate(R.layout.chooser_layout, this, true)
        val colorBox = findViewById<FrameLayout>(R.id.color_box)
        val updateButton = findViewById<MaterialButton>(R.id.btn_update)

        updateButton.setOnClickListener {
            val colorIndex = (0..2).random()
            colorBox.setBackgroundColor(colors[colorIndex])
        }
    }

}
```

Ahora, usando Compose se resume a esto.

```kotlin
@Composable
fun Chooser() {
    val colors = arrayOf(Color.Red, Color.Blue, Color.Green)
    var color by remember { mutableStateOf(Color.Red) }

    Column(
        modifier = Modifier.background(Color.White).padding(16.dp)
    ) {
        Box(modifier = Modifier.fillMaxWidth().height(400.dp).background(color))
        Button(
            modifier = Modifier.align(Alignment.CenterHorizontally).padding(vertical = 16.dp),
            onClick = { color = colors.random() }) {
            Text(text = "Update color")
        }
    }
}
```

El resultado de ambos códigos el el mismo, pero la dificultad para definir el mismo escenario es abismal, siendo que con Compose, es mucho más fácil y claro el definir la view y el comportamiento al mismo tiempo en un solo archivo. Podemos ver la view generada en ambos casos en la imagen de abajo.

<img width="297" height="388" alt="Screenshot 2023-06-06 at 12 57 51" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/ec8da2c8-94f8-4adb-a180-254c7acb40af">


Esto nos permite que nuestras views sean más cohesivas y menos acopladas, haciendo que podamos reutilizar código una y otra vez sin que se haga sumamente compleja la implementación y el entendimiento para otros desarrolladores del código.

 

El cascarón o nuestra clase base continua siendo un Activity o en este caso un MainActivity, es importante que no veamos como el contenedor maestro al Activity y queramos concentrar todo dentro de uno mismo, podemos ver más a los composables como fragments para no perder el foco de como manejar el concentrado de nuestras vistas.

En código se vería algo como lo siguiente.

```kotlin
class MainActivity: ComponentActivity() {
  override fun onCreate(savedInstanceState: Bundle?) {
		super.onCreate(savedInstanceState)
		setContent {
			Text("Hola Mundo")
		}
	}
}
```

Si quieres crear un custom Text o más bien un Compose View, puedes crear una función y que en su interior tenga un Text con las características que deseas.

```kotlin
@Composable
fun Title(text: String) {
	Text(
		text = text,
		color = Color.DeepBlue,
		fontSize = 24.sp,
		textAslign = TextAlign.Center,
		style = TextStyle(fontWeight = FontWeight.Bold)
	)
}
```

En compose los elementos se colocan de manera jerárquica, quiere decir que están posicionados uno dentro de otro en forma de árbol.

```kotlin
Composable {
	Composable {
		Composable {
		}
		Composable {
		}
	}
}
```

Debemos tener mucho cuidado de cómo creamos nuestros custom views, con el fin de evitar que el código quede profundamente anidado y sea más difícil su mantenimiento y entendimiento para otros desarrolladores.

Los Composables más comunes son los que fungen como un layout base como pueden ser: Column, Row y Box.

<image width="480" height="270" alt="layouts" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/f4ca712f-288a-4b1e-aa68-09842c51f40e" />

Los cuales nos ayudan a sustituir a los layouts como LinearLayout. Estos nos sirven para organizar nuestras vistas o composables de una manera más ordenada y óptima.

### Box

El composable `Box`, funge más bien como un `Stack`, esto quiere decir que nos permite colocar Views una encima de otra, cada view va tomando el `z-index` de acuerdo al orden en que fue definido comenzando del 0, eso quiere decir, que el primero será el del fondo y el último el que esté por encima de los demás. Esto puede cambiarse con el modifier `zIndex`.

```kotlin
@Composable
fun BoxExample() {
    val modifier = Modifier.size(50.dp, 50.dp).clipRounded()
    Box(
        modifier = Modifier.size(120.dp, 120.dp).padding(12.dp)
    ) {
        Box(
            modifier = modifier.background(Color.Red).align(Alignment.TopStart)
        )
        Box(
            modifier = modifier.background(Color.Blue).align(Alignment.Center)
        )
        Box(
            modifier = modifier.background(Color.Green).align(Alignment.BottomEnd)
        )
    }
}
```

Con el código anterior podríamos obtener la siguiente vista.

![Box](https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/7d571a71-7d0f-4c0c-83ec-69de544c02cb)

### Column

Los siguientes dos composables, que fungen como linear layout son Row y Column, los cuales nos permiten acomodar nuestras vistas de forma horizontal o vertical respectivamente.

Por ejemplo, si necesitamos el comportamiento de un LinearLayout con la alineación vertical, podríamos utilizar un column y agregar nuestras vistas una debajo de otra, según el orden que necesitemos.

```kotlin
@Composable
fun VerticalExample() {
    val modifier =
        Modifier.fillMaxWidth().height(70.dp).padding(12.dp).clipRounded()
    Column(
        modifier = Modifier.width(120.dp)
    ) {
        Box(
            modifier = modifier.background(Color.Red)
        )
        Box(
            modifier = modifier.background(Color.Blue)
        )
        Box(
            modifier = modifier.background(Color.Green)
        )
    }
}
```

Las vistas dentro de nuestro Column view se verían de la siguiente manera.

<img width="241" alt="Column" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/5709ebf3-a16c-490e-9542-c0295dfafcec">

### Row

De la misma manera podríamos utilizar el column para el mismo comportamiento pero de manera horizontal.

```kotlin
@Composable
fun HorizontalExample() {
    val modifier = Modifier.size(80.dp, 70.dp).padding(12.dp).clipRounded()
    Row(
        modifier = Modifier.height(70.dp)
    ) {
        Box(
            modifier = modifier.background(Color.Red)
        )
        Box(
            modifier = modifier.background(Color.Blue)
        )
        Box(
            modifier = modifier.background(Color.Green)
        )
    }
}
```

El resultado sería el siguiente.

<img width="448" alt="Row" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/08a403b0-df37-488b-ac47-da479100a90e">

Como podemos ver en los ejemplos anteriores, el uso del XML fue estrictamente removido, al grado de remover definiciones que eran muy cómodas de hacer como la navegación, ahora todo se define a través de Kotlin.

Código completo del ejemplo, [link](https://github.com/anahisalgado1/KMM-Tutorials/wiki/compose-full-code-example).