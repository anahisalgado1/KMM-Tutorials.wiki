# Implementation
This implementation only applies for android since Dagger is not a  pure kotlin library.

1. We need to create a class to extend the `Application` class and add the `@HiltAndroidApp` decorator as following. In this case we will continue with Note application.

```kotlin
@HiltAndroidApp
class NoteApp: Application()
```

1. Now, we need to define above class into `AndroidManifest` file, and it’d look like this.

```kotlin
<application
    android:name=".NoteApp"
    ...
		>
		...
</application>
```

1. Once we define the previous one, we will create our `AppModule`.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object AppModule {

    @Provides
    @Singleton
    fun provideSqlDriver(app: Application): SqlDriver {
        return DataBaseDriverFactory(app).createDriver()
    }

    @Provides
    @Singleton
    fun provideNoteDataSource(db: SqlDriver): NoteDataSource {
        return NoteDataSourceImpl(NoteDataBase(db))
    }
}
```

We need to annotate our class with `@Module` decorator in order to Dagger treat it like a Component or Graph, as well, let’s add `@InstallIn()` to notice to Dagger that this component will be installed like a `Singleton` and it will be alive through all app lifecycle.

Dagger documentation advice us using object rather a class to improve the performance.

As you can see, this implementation was made according the [[SqlDeLight](https://www.notion.so/494d6907ee83455cac3fb48c9a45ea10?pvs=21)](https://www.notion.so/494d6907ee83455cac3fb48c9a45ea10?pvs=21) page documentation.

We created two methods which will provide us the `SqlDriver` that represents our data base and `NoteDataSource` which will provide us the `DataSource` implementation

1. We need to tell to Dagger where we will need that it install those provider objects, and we indicate this using `@AndroidEntryPoint` on our Activity class which will use and implement those instances.

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity()
```

1. Previous instances will be used through our respective view models. In this case we will create a ViewModel for NoteListScreen which will be used into MainActivity class.

```kotlin
@HiltViewModel
class NoteListViewModel @Inject constructor(
    private val dataSource: NoteDataSource,
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {}
```

We defined a `NoteListViewModel` class which extends from `ViewModel` class and we annotated with `@HiltViewModel` decorator to indicate this class will be injected from Dagger, we need to add `@Inject` decorator and a constructor to allow to Dagger provide us those instance which we will need.

1. Let’s consume our view model from the View we’ll put into the `MainActivity` class.

```kotlin
@Composable
fun NoteListScreen(
    viewModel: NoteListViewModel = hiltViewModel()
) {}
```

To get the viewModel object by injection using Dagger we only need to get it from `hiltViewModel()`