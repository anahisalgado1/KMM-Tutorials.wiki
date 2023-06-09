# MVI

MVI is an acronym for Model-View-Intent though basically exists two mainly components interacting into this architecture pattern which are Model and View getting communication with each other through of Intents or Events.

Model: is as commonly the business or domain layer where we going to have all logic and data state.

View: is the layer where we going to render all information grabbed from the domain layer.

Mainly the `View` will send an `Intent`/`Event` from the user interaction to the `Model`, then `Model` will determine which operation it must to trigger and finally will response to the `View` with a `State`. This flow always run in just one direction and is called Unidirectional State Flow.

<image width="412" height="290" alt="flow" src="https://github.com/anahisalgado1/KMM-Tutorials/assets/104996791/b5e88ec5-d0d9-41f7-8485-3a9622515fef" />


This architecture provide us an isolated way to manage all flows, catch easier all errors and reinforce single responsibility on all the project.

# Basics

We will create a data state model to manage the state that the model layer will provide us.

```kotlin
sealed class DataState<out T> {
    //Idle state refers the view is inactive or on initial state
    object Idle: DataState<Nothing>()
    //Loading state means that the data is being requested
    object Loading: DataState<Nothing>()
    //Error state provides the exception when is thrown
    data class Error(val exception: Exception): DataState<Nothing>()
    //Success state allows get whatever data type we need
    data class Success<out T>(val data: T): DataState<T>()
}
```

Creating a empty interface in order to implement it from our Intent class we will create later.

```kotlin
interface BaseIntent
```

Creating a base view model class to make mandatory the data state observation on every view model we implement.

```kotlin
abstract class BaseViewModel<T: BaseIntent> : ViewModel() {

    private var _intent: BaseIntent? = null

    protected val event: T
        get() = _intent as T

    abstract fun onTriggerEvent(eventType: T)
}
```

Creating an Intent class to manage the Intents/Events from the UI.

```kotlin
sealed class NoteIntent: BaseIntent {
    data class InsertNote(val note: Note): NoteIntent()
    data class DeleteNote(val id: Long): NoteIntent()
    object GetNotes: NoteIntent()
}
```

We will asume that our data source class should behave like this.

```kotlin
interface NoteDataSource {
    suspend fun insertNote(note: Note)
    suspend fun getAllNotes(): List<Note>
    suspend fun deleteNoteById(id: Long)
}
```

Creating a implementation for the data source, we will skip this unnecessary step. Then we create a view model and let’s implement our BaseViewModel class.

```kotlin
class NoteListViewModel(
    private val noteDataSource: NoteDataSource
) : BaseViewModel<NoteIntent>() {

    private val _dataState = 
			MutableStateFlow<DataState<List<Note>>>(DataState.Idle)
    val dataState: StateFlow<DataState<List<Note>>>
        get() = _dataState

    private fun deleteNote(id: Int) {
        setState(DataState.Loading)
        viewModelScope.launch {
            noteDataSource.deleteNoteById(id)
            loadNotes()
        }
    }

    private fun loadNotes() {
        setState(DataState.Loading)
        viewModelScope.launch {
            val notes = noteDataSource.getAllNotes()
            setState(DataState.Success(notes))
        }
    }

    private fun insertNote(note: Note) {
        setState(DataState.Loading)
        viewModelScope.launch {
            noteDataSource.insertNote(note)
            loadNotes()
        }
    }

    private fun setState(state: DataState<List<Note>>) {
        _dataState.value = state
    }

    override fun onTriggerEvent(eventType: NoteIntent) {
        viewModelScope.launch {
            when (eventType) {
                is NoteIntent.DeleteNote -> deleteNote(eventType.id)
                is NoteIntent.InsertNote -> insertNote(eventType.note)
                is NoteIntent.GetNotes -> loadNotes()
            }
        }
    }

}
```

As you can see, we override the onTriggerEvent which handles all event we ask it and then it calls respective method or flow.

Now, on our view we will call our viewmodel and then, we will observe the changes on our dataState to handle every change this through.

```kotlin
@Composable
fun NoteListScreen(
    viewModel: NoteListViewModel = getViewModel()
) {
    val noteState by viewModel.dataState.collectAsState()

    LaunchedEffect(key1 = true) {
        //GETNOTES INTENT
        viewModel.onTriggerEvent(NoteIntent.GetNotes)
        //DELETENOTE INTENT
        //we could call viewModel.onTriggerEvent(NoteIntent.DeleteNote(/*adding the right id*/))
        //when we want to remove a note

        //INSERTNOTE INTENT
        //we could call viewModel.onTriggerEvent(NoteIntent.InsertNote(/*adding a note obj*/))
    }

    when (noteState) {
        //SHOW OUR LIST WITH DATA RETRIEVED
        is DataState.Success<List<Note>> -> {}
        //SHOW A LOADER WHEN THE STATE IS IDLE OR LOADING
        is DataState.Idle, DataState.Loading -> CircularProgressIndicator()
        //SHOW AN ERROR IF HAPPENS
        is DataState.Error -> Text(text = "something went wrong")
    }
}
```

As you can see in the above code, we subscribed to the data state from the UI and handled whatever it changes, and we call to the onTriggerEvent method which handles the intent/event state to notice to the view model we need any other data.
