``` kotlin

@Composable
fun BoxExample() {
    val modifier = Modifier
        .size(50.dp, 50.dp)
        .clipRounded()
    Box(
        modifier = Modifier
            .size(120.dp, 120.dp)
            .padding(12.dp)
    ) {
        Box(
            modifier = modifier
                .background(Color.Red)
                .align(Alignment.TopStart)
        )
        Box(
            modifier = modifier
                .background(Color.Blue)
                .align(Alignment.Center)
        )
        Box(
            modifier = modifier
                .background(Color.Green)
                .align(Alignment.BottomEnd)
        )
    }
}

@Preview
@Composable
fun PreviewBox() {
    DottedBox {
        BoxExample()
    }
}

@Composable
fun VerticalExample() {
    val modifier =
        Modifier
            .fillMaxWidth()
            .height(70.dp)
            .padding(12.dp)
            .clipRounded()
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

@Preview
@Composable
fun PreviewVertical() {
    DottedBox {
        VerticalExample()
    }
}

@Composable
fun HorizontalExample() {
    val modifier = Modifier
        .size(80.dp, 70.dp)
        .padding(12.dp)
        .clipRounded()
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

@Preview
@Composable
fun PreviewHorizontal() {
    DottedBox {
        HorizontalExample()
    }
}

val dottedStroke = Stroke(
    width = 8f,
    pathEffect = PathEffect.dashPathEffect(floatArrayOf(20f, 20f), 0f)
)

val dottedModifier =
    Modifier
        .background(Color.White)
        .padding(10.dp)
        .drawBehind { drawRoundRect(color = Color.Black, style = dottedStroke) }

@Composable
private fun DottedBox(content: @Composable () -> Unit) {
    Box(modifier = dottedModifier) {
        content()
    }
}

fun Modifier.clipRounded() = clip(RoundedCornerShape(5.dp))

@Composable
fun Chooser() {
    val colors = arrayOf(Color.Red, Color.Blue, Color.Green)
    var color by remember { mutableStateOf(Color.Red) }

    Column(
        modifier = Modifier
            .background(Color.White)
            .padding(16.dp)
    ) {
        Box(modifier = Modifier
            .fillMaxWidth()
            .height(400.dp)
            .background(color))
        Button(
            modifier = Modifier
                .align(Alignment.CenterHorizontally)
                .padding(vertical = 16.dp),
            onClick = { color = colors.random() }) {
            Text(text = "Update color")
        }
    }
}

@Preview
@Composable
fun PreviewChooser() {
    Box(
        modifier = Modifier.size(400.dp, 700.dp)
    ) {

        Chooser()
    }
}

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

@Preview
@Composable
fun PreviewStatefulView() {
    StateHolderView()
}

@Composable
fun StateHoistingView(title: String, onClick: () -> Unit) {
    Button(onClick = onClick) {
        Text(text = title)
    }
}
```