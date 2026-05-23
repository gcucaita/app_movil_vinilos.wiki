Documento de Arquitectura Sprint 3
<br>
<br>
Consultar [aquí](https://uniandes-my.sharepoint.com/:b:/g/personal/g_cucaita_uniandes_edu_co/IQAet73JY3VFQaeR3Dr0Hu9NAfizMQ4WG1lCkS7YqRIMJUg?e=ZA6GT4)

# Resumen de Estrategia de Arquitectura Movil - Vinilos

## 1. Contexto

Este documento resume la estrategia de arquitectura movil definida para la aplicacion **Vinilos**, desarrollada por el grupo **Debuggers**. La arquitectura propuesta permite implementar las historias de usuario relacionadas con la consulta del catalogo musical, detalle de entidades, creacion de albumes y asociacion de tracks.

La solucion parte de una aplicacion Android desarrollada en **Kotlin**, integrada con una **API REST** existente. Su diseno busca mantener una estructura desacoplada, testeable y facil de evolucionar a medida que se incorporan nuevas funcionalidades.

## 2. Objetivo arquitectonico

El objetivo principal es definir una arquitectura movil que permita implementar las historias de usuario **HU01 a HU08**, garantizando:

- Separacion de responsabilidades entre interfaz, estado, datos y comunicacion remota.
- Mantenibilidad del codigo ante nuevas pantallas o entidades del catalogo.
- Testabilidad de ViewModels, repositorios y adaptadores de servicio.
- Reutilizacion de componentes comunes para consultas, detalle y operaciones de escritura.
- Coherencia entre el diseno arquitectonico y la implementacion en Android.

Para lograrlo, la solucion adopta los patrones **MVVM**, **Repository** y **Service Adapter**.

## 3. Alcance funcional

La arquitectura cubre tres grupos funcionales principales:

| Grupo funcional | Historias de usuario | Responsables | Impacto arquitectonico |
|---|---|---|---|
| Flujo base de albumes | HU01 - Consultar catalogo de albumes<br>HU02 - Consultar detalle de un album | Danna | Consulta, navegacion y visualizacion de detalle. |
| Consulta de artistas y coleccionistas | HU03 - Listado de artistas<br>HU04 - Detalle de artista<br>HU05 - Listado de coleccionistas | Felipe y Diego | Consumo remoto, manejo de estados de UI y navegacion al detalle. |
| Detalle y operaciones de catalogo | HU06 - Detalle de coleccionista<br>HU07 - Crear album<br>HU08 - Asociar tracks con un album | Diego y Gonzalo | Formularios, validaciones, mensajes de resultado y actualizacion de informacion. |

En total, el complemento arquitectonico amplía la solucion desde la consulta de albumes hacia un catalogo musical mas completo, incorporando artistas, coleccionistas y operaciones de escritura.

## 4. Drivers arquitectonicos y restricciones

Los principales drivers definidos para la solucion son:

- **Plataforma objetivo:** la aplicacion debe ejecutarse en Android y desarrollarse en Kotlin.
- **Consumo remoto:** la app debe integrarse con una API REST ya existente.
- **Mantenibilidad:** agregar nuevas pantallas no debe obligar a reescribir la capa de acceso a datos.
- **Testabilidad:** los ViewModels, repositorios y adaptadores deben poder probarse de forma aislada mediante mocks.
- **Experiencia de usuario:** la interfaz debe manejar estados de carga, exito, vacio y error.
- **Escalabilidad funcional:** la arquitectura debe permitir agregar nuevas entidades sin duplicar patrones.
- **Operaciones de escritura controladas:** la creacion de albumes y asociacion de tracks requieren validaciones, control de errores y retroalimentacion clara.
- **Consistencia de datos:** despues de crear o modificar informacion, se debe refrescar o invalidar la cache relacionada.

## 5. Estilo arquitectonico

La solucion conserva una arquitectura en capas con dependencias unidireccionales. Cada capa tiene una responsabilidad clara:

| Capa | Responsabilidad |
|---|---|
| UI | Renderizar pantallas, capturar acciones del usuario y observar estados. |
| ViewModel | Administrar el estado de presentacion y coordinar acciones de consulta o escritura. |
| Repository | Centralizar el acceso a datos por dominio y decidir si usar cache o API remota. |
| Service Adapter | Encapsular Retrofit, endpoints, DTOs, mapeos y manejo de errores HTTP. |
| Domain / Model | Representar las entidades principales de negocio como albumes, artistas, coleccionistas y tracks. |
| Cache | Almacenar temporalmente datos consultados para reducir llamadas y mejorar respuesta. |

## 6. Patrones adoptados

### MVVM

La vista observa el estado expuesto por el ViewModel y delega acciones como cargar informacion, reintentar, crear albumes o asociar tracks. Esto evita que Activities o Fragments tengan logica de red o reglas de negocio.

Fragmento representativo desde la vista:

```kotlin
albumListViewModel.uiState.observe(this) { state ->
    when (state) {
        is AlbumListUiState.Loading -> {
            loadingIndicator.visibility = View.VISIBLE
        }
        is AlbumListUiState.Success -> {
            allAlbums = state.albums
            applyFilters()
        }
        is AlbumListUiState.Error -> {
            errorText.visibility = View.VISIBLE
        }
    }
}

albumListViewModel.loadAlbums()
```

Fragmento representativo desde el `ViewModel`:

```kotlin
private val _uiState = MutableLiveData<AlbumListUiState>(AlbumListUiState.Loading)
val uiState: LiveData<AlbumListUiState> = _uiState

fun loadAlbums() {
    _uiState.value = AlbumListUiState.Loading

    viewModelScope.launch {
        val albums = albumRepository.getAllAlbums()
        _uiState.value = if (albums != null) {
            AlbumListUiState.Success(albums)
        } else {
            AlbumListUiState.Error("Unable to load albums")
        }
    }
}
```

Estos fragmentos evidencian el patron MVVM: la vista observa y renderiza estado, mientras el `ViewModel` coordina la obtencion de datos sin acoplar la UI a la red.

### Repository

Los repositorios centralizan las operaciones por dominio. Se proponen repositorios como:

- `AlbumRepository`
- `ArtistRepository`
- `CollectorRepository`

Esta decision evita duplicidad de logica y permite que los ViewModels consuman una interfaz estable de datos.

### Service Adapter

Los adaptadores de servicio encapsulan la comunicacion con la API REST. Su responsabilidad es construir requests, consumir endpoints, transformar DTOs en modelos de dominio y homogenizar errores tecnicos.

### UI State

Los estados de UI permiten representar de forma explicita el resultado de cada operacion:

- `Loading`
- `Success`
- `Empty`
- `Error`
- `Submitting`
- `ValidationError`
- `SubmitSuccess`
- `SubmitError`

Esta separacion ayuda a diferenciar consultas de operaciones de escritura.

## 7. Manejo de corrutinas y cache

La arquitectura mueve el trabajo costoso de red, cache y procesamiento fuera del hilo principal mediante corrutinas.

Antes, el `ViewModel` iniciaba operaciones desde `viewModelScope.launch`, que usa el hilo principal por defecto. Aunque Retrofit puede suspender correctamente, la logica de reintentos, espera, lectura y escritura de cache podia quedar acoplada al flujo iniciado desde la UI.

Con la mejora propuesta:

- Los repositorios reciben un `CoroutineDispatcher` inyectable.
- Por defecto se usa `Dispatchers.IO`.
- Las operaciones de red, cache y reintentos se ejecutan con `withContext(ioDispatcher)`.
- El ViewModel conserva su responsabilidad de publicar estados hacia la UI.

Esto mantiene limpio el patron MVVM y mejora el rendimiento de la aplicacion.

La implementacion del repositorio refleja esta decision:

```kotlin
class AlbumRepository(
    private val albumServiceAdapter: AlbumServiceAdapter = AlbumServiceAdapter(),
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO,
)
```

Y el uso de cache queda centralizado en la capa de datos:

```kotlin
suspend fun getAllAlbums(): List<Album>? = withContext(ioDispatcher) {
    CacheManager.getAlbumsList()?.let { return@withContext it }

    val response = albumServiceAdapter.getAlbums()
    if (response.isSuccessful) {
        val albums = response.body()
        albums?.let { CacheManager.putAlbumsList(it) }
        return@withContext albums
    }

    null
}
```

Con esto se evidencia que el cache no se administra en la vista, sino en el `Repository`, respetando la separacion de responsabilidades.

## 8. Resumen de diagramas

El documento incluye diagramas que explican la organizacion de la solucion:

- **Diagrama de paquetes:** muestra una estructura por capas donde la UI depende de ViewModels, los ViewModels de repositorios y los repositorios de adaptadores de servicio.
- **Diagrama de componentes:** presenta la colaboracion entre actividades, ViewModels, repositorios, cache, adaptadores y API REST.
- **Diagrama de clases:** resume las entidades y colaboraciones principales para albumes, artistas, coleccionistas y tracks.
- **Diagrama de flujo:** describe el proceso de consulta, uso de cache, consumo remoto, actualizacion de estado y manejo de errores.

Estos diagramas evidencian que la arquitectura mantiene dependencias controladas y reutiliza el mismo pipeline para las diferentes historias de usuario.

## 9. Estrategia de pruebas

La estrategia de pruebas se divide en varios niveles:

| Nivel de prueba | Que se valida | Historias relacionadas |
|---|---|---|
| Unitarias de ViewModel | Transiciones entre `Loading`, `Success`, `Empty`, `Error`, `Submitting` y `ValidationError`. Tambien validaciones de formularios. | HU03, HU04, HU05, HU06, HU07, HU08 |
| Unitarias de Repository | Llamado correcto a adaptadores, mapeo de respuestas y propagacion de errores controlados. | HU03, HU04, HU05, HU06, HU07, HU08 |
| Pruebas de Service Adapter | Construccion correcta de requests, endpoints, payloads y manejo de errores HTTP. | HU03, HU04, HU05, HU06, HU07, HU08 |
| Pruebas de interfaz | Render de listados, detalles, formularios, mensajes de error, navegacion y acciones de reintento. | HU03, HU04, HU05, HU06, HU07, HU08 |

### Estrategia utilizada en la implementacion

En la implementacion del proyecto se aplico una estrategia mixta que combina pruebas unitarias, pruebas de capa de datos y pruebas instrumentadas de interfaz:

- **Pruebas unitarias de repositorios:** se usaron clases `FakeVinilosApiService` para simular respuestas exitosas, errores HTTP y excepciones de red. Esto permitio validar escenarios como `success`, `error`, `exception`, uso de cache e invalidacion posterior al refresco o a operaciones de escritura.
- **Pruebas unitarias de Service Adapter:** se verifico que los adaptadores delegaran correctamente en la API y reenviaran parametros y payloads esperados.
- **Pruebas unitarias de ViewModel y UI state:** se validaron las transiciones de estado publicadas hacia la interfaz, asegurando consistencia entre `Loading`, `Success` y `Error`.
- **Pruebas instrumentadas de interfaz:** se usaron `AndroidJUnit4`, `Espresso` y `ActivityTestRule` para validar renderizado de listas, detalle de albumes, navegacion, reintentos y mensajes visibles para el usuario.
- **Sincronizacion de pruebas asincronas:** para evitar falsos positivos o pruebas inestables, se utilizo `EspressoIdlingResource`, permitiendo sincronizar correctamente las corrutinas y llamadas remotas simuladas con las validaciones de UI.

Ejemplo de prueba unitaria del repositorio para validar el uso de cache:

```kotlin
@Test
fun `getAllAlbums sirve desde cache en la segunda llamada`() = runBlocking {
    val expected = catalogo()
    val api = FakeVinilosApiService(onGetAlbums = { Response.success(expected) })
    val repository = AlbumRepository(api)

    repository.getAllAlbums()
    repository.getAllAlbums()

    assertEquals(1, api.getAlbumsCalls)
}
```

Ejemplo de prueba de interfaz para validar carga y render:

```kotlin
@Test
fun displaysAlbumsLoadedFromApi() {
    RetrofitInstance.setApiForTesting(
        FakeVinilosApiService(
            albumResponses = ArrayDeque(listOf({ Response.success(sampleAlbums()) })),
            albumDetails = mapOf(1 to sampleAlbumDetail()),
        )
    )

    launchActivity()

    onView(withId(R.id.albumsRecyclerView)).check(matches(isDisplayed()))
    onView(allOf(withId(R.id.albumTitleText), withText("Kind of Blue")))
        .check(matches(isDisplayed()))
}
```

Ejemplo de sincronizacion para pruebas asincronas con Espresso:

```kotlin
@Before
fun setUp() {
    CacheManager.clearAllCaches()
    IdlingRegistry.getInstance().register(EspressoIdlingResource.countingIdlingResource)
}
```

### Criterios cubiertos por la estrategia

La estrategia de pruebas utilizada busca validar no solo el resultado funcional, sino tambien la coherencia arquitectonica de la solucion:

- Que la vista reaccione a cambios de estado sin contener logica de datos.
- Que los `ViewModel` coordinen correctamente el flujo entre UI y repositorios.
- Que los repositorios encapsulen cache, reintentos y consumo remoto.
- Que los adaptadores de servicio mantengan aislado el acceso a la API.
- Que los escenarios de error, vacio, refresco e invalidacion de cache se comporten de forma controlada.

### Beneficio arquitectonico

Esta estrategia de pruebas refuerza la arquitectura propuesta porque valida cada capa de manera aislada y tambien en integracion parcial con la interfaz. En consecuencia, no solo se comprueba que la aplicacion funcione, sino que el patron **MVVM**, el uso de **Repository**, el **Service Adapter** y la gestion de **cache** se esten aplicando de forma consistente en el codigo.

## 10. Conclusion

La arquitectura propuesta permite extender la aplicacion Vinilos sin cambiar el estilo base definido inicialmente. La solucion conserva **MVVM** para separar UI y estado, **Repository** para centralizar el acceso a datos, **Service Adapter** para aislar la API REST y **corrutinas** para ejecutar trabajo de IO fuera del hilo principal.

Con esta evolucion, la app deja de cubrir solamente la consulta de albumes y pasa a soportar un catalogo musical mas completo, incluyendo artistas, coleccionistas, creacion de albumes y asociacion de tracks.

En terminos arquitectonicos, la solucion queda preparada para crecer por nuevos dominios sin que cada historia de usuario se convierta en una implementacion aislada. Se mantiene una base ordenada, testeable y reutilizable para futuras funcionalidades del proyecto.
