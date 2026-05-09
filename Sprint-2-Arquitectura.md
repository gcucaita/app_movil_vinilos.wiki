Documento de Arquitectura Sprint 2 
<br>
<br>
Consultar [aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/da_gonzalezm1_uniandes_edu_co/IQBH_EMVnhHGR5n7KbKKb3ykAT3oYbCQQHgeEWOuB062lPQ?e=h6EUlq)

# Coherencia entre el código y el diseño arquitectónico

El código de la aplicación implementa de forma consistente el diseño arquitectónico definido para el proyecto, siguiendo una arquitectura por capas con enfoque **MVVM** (*Model - View - ViewModel*).

Esto significa que:

- La interfaz no contiene lógica de acceso a datos.
- El `ViewModel` administra el estado de la UI.
- El `Repository` centraliza la obtención de información desde caché o servicios remotos.

---

## Cómo se evidencia MVVM en el código

## 1. La Vista observa estado y delega acciones

En MVVM, la vista no consulta directamente la API ni manipula la lógica de negocio. Su responsabilidad es observar el estado expuesto por el `ViewModel` y reaccionar a eventos del usuario.

```kotlin
albumListViewModel.uiState.observe(this) { state ->
    when (state) {
        is AlbumListUiState.Loading -> {
            loadingIndicator.visibility = View.VISIBLE
            errorText.visibility = View.GONE
        }
        is AlbumListUiState.Success -> {
            allAlbums = state.albums
            loadingIndicator.visibility = View.GONE
            errorText.visibility = View.GONE
            setupChips(allAlbums)
            applyFilters()
        }
        is AlbumListUiState.Error -> {
            loadingIndicator.visibility = View.GONE
            errorText.visibility = View.VISIBLE
        }
    }
}
```

También delega eventos al `ViewModel`, en lugar de resolverlos directamente:

```kotlin
refreshButton.setOnClickListener {
    animateRefreshTap()
    albumListViewModel.refreshAlbums()
}
```

Esto evidencia que la vista cumple un rol pasivo:

- Renderiza el estado.
- Reacciona a los cambios del `ViewModel`.
- Transmite acciones del usuario sin resolver lógica de negocio.

---

## 2. El ViewModel administra el estado de la UI

El `ViewModel` actúa como intermediario entre la vista y la capa de datos. Expone un estado observable y coordina la carga de información.

```kotlin
class AlbumListViewModel(
    private val albumRepository: AlbumRepository = AlbumRepository()
) : ViewModel() {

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
}
```

Aquí se observa claramente el patrón MVVM:

- El `ViewModel` no depende de la vista.
- Expone un `LiveData` que la vista observa.
- Orquesta la llamada al repositorio.
- Traduce la respuesta en estados de UI.

---

## 3. El Repository centraliza la lógica de datos

En una implementación MVVM por capas, el `Repository` encapsula la lógica de acceso a datos y evita que la vista o el `ViewModel` conozcan detalles de infraestructura.

```kotlin
suspend fun getAllAlbums(): List<Album>? = withContext(ioDispatcher) {
    CacheManager.getAlbumsList()?.let { cachedAlbums ->
        return@withContext cachedAlbums
    }

    val response = albumServiceAdapter.getAlbums()
    if (response.isSuccessful) {
        val albums = response.body()
        albums?.let { CacheManager.putAlbumsList(it) }
        return@withContext albums
    }

    null
}
```

Este fragmento muestra que el repositorio:

- Consulta primero la caché.
- Decide cuándo ir a red.
- Encapsula la lógica de acceso a datos.
- Devuelve al `ViewModel` un resultado ya resuelto.

---

## 4. El acceso a servicios está encapsulado

La comunicación con la API está aislada en un componente específico de la capa de datos.

```kotlin
class AlbumServiceAdapter(
    private val apiService: VinilosApiService = RetrofitInstance.api
) {
    suspend fun getAlbums(): Response<List<Album>> = apiService.getAlbums()
    suspend fun getAlbum(id: Int): Response<Album> = apiService.getAlbum(id)
}
```

Esto refuerza la separación de responsabilidades:

- El `ViewModel` no conoce Retrofit.
- La vista no conoce detalles de red.
- La comunicación con servicios externos queda encapsulada en una clase especializada.

---

## 5. El estado de la interfaz está modelado explícitamente

Otro rasgo importante de MVVM es representar el estado de la UI como una estructura clara y observable.

```kotlin
sealed interface AlbumListUiState {
    data object Loading : AlbumListUiState
    data class Success(val albums: List<Album>) : AlbumListUiState
    data class Error(val message: String? = null) : AlbumListUiState
}
```

Este enfoque permite que la vista reaccione de manera declarativa a cambios de estado, en lugar de mezclar lógica de presentación con lógica de datos.

---

# Manejo de corrutinas y caché

## Corrutinas

El proyecto usa **corrutinas** para ejecutar operaciones de red y acceso a datos sin bloquear el hilo principal de Android.

## Flujo general

1. La vista dispara una acción, por ejemplo, cargar el catálogo.
2. El `ViewModel` ejecuta la operación usando `viewModelScope.launch`.
3. El `Repository` mueve el trabajo pesado a `Dispatchers.IO` mediante `withContext(ioDispatcher)`.
4. Cuando termina la operación, el resultado vuelve al `ViewModel`.
5. El `ViewModel` actualiza el `uiState`.
6. La vista reacciona al nuevo estado.

## Implementación

En `AlbumRepository.kt`, línea 14, se define un dispatcher de entrada:

```kotlin
class AlbumRepository(
    private val albumServiceAdapter: AlbumServiceAdapter = AlbumServiceAdapter(),
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO,
)
```

Las operaciones principales del repositorio se ejecutan en IO:

```kotlin
suspend fun getAllAlbums(): List<Album>? = withContext(ioDispatcher) {
    ...
}

suspend fun getAlbum(id: Int): Album? = withContext(ioDispatcher) {
    ...
}
```
# Caché

El proyecto implementa una **caché en memoria** para evitar llamadas repetidas al backend cuando los datos ya fueron cargados previamente.

## Componente principal

La caché se centraliza en `CacheManager`, ubicado en `CacheManager.kt`, línea 1.

Usa `LruCache` para almacenar temporalmente la lista de álbumes:

```kotlin
private val albumsListCache = LruCache<String, List<Album>>(DEFAULT_CACHE_MAX_SIZE)
```

## Operaciones disponibles

- `getAlbumsList()`: obtiene la lista si ya está en memoria.
- `putAlbumsList(albums)`: guarda la lista cargada.
- `invalidateAlbumsListCache()`: invalida solo la lista de álbumes.
- `clearAllCaches()`: limpia toda la caché.

Los métodos están marcados con `@Synchronized` para evitar inconsistencias en accesos concurrentes.

# Relación entre corrutinas y caché

La caché y las corrutinas trabajan juntas dentro del repositorio:

- La decisión de usar caché o ir a red ocurre en la capa de datos.
- Esa lógica se ejecuta dentro de `Dispatchers.IO`.
- El `ViewModel` no necesita conocer detalles de red, caché o concurrencia.

Esto mantiene el patrón **MVVM** limpio:

| Capa | Responsabilidad |
|---|---|
| `View` | Renderiza el estado. |
| `ViewModel` | Coordina acciones y expone `uiState`. |
| `Repository` | Resuelve datos, caché y threading. |
| `Model` | Representa la información del dominio. |

---

# Diagrama de flujo

