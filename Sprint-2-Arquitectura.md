Documento de Arquitectura Sprint 2 
<br>
<br>
Consultar [aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/da_gonzalezm1_uniandes_edu_co/IQBH_EMVnhHGR5n7KbKKb3ykAT3oYbCQQHgeEWOuB062lPQ?e=h6EUlq)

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

