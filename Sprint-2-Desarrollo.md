Sprint 2 Desarrollo
# Desarrollo - Semana 1 Sprint 2

## Objetivo de la semana

Durante la primera semana del segundo sprint se avanzó en la estabilización técnica del proyecto y en la implementación de funcionalidades relacionadas con la consulta de datos desde el backend.  
El trabajo se concentró en mejorar el manejo de concurrencia, agregar una estrategia de caché en memoria, avanzar en la historia de usuario **HU05 - Consultar listado de coleccionistas**, fortalecer las pruebas y refactorizar el workflow de integración continua.

---

## Avances principales

| Frente de trabajo | Estado | Descripción |
|---|---|---|
| Corrutinas | En progreso / Implementado parcialmente | Se incorporó el uso de corrutinas para ejecutar operaciones de red y acceso a datos sin bloquear el hilo principal de Android. |
| Caché | En progreso / Implementado parcialmente | Se agregó una caché en memoria para reducir llamadas repetidas al backend cuando la información ya fue consultada previamente. |
| HU05 - Consultar listado de coleccionistas | En progreso | Se avanzó en la conexión con el backend para obtener el listado de coleccionistas desde la aplicación. |
| Pruebas | En mejora | Se realizaron ajustes para facilitar pruebas unitarias y validar mejor el comportamiento de repositorios y estados de UI. |
| Workflow | Refactorizado | Se mejoró la estructura del workflow para facilitar la ejecución de validaciones, pruebas y futuras integraciones. |

---

# 1. Manejo de corrutinas

## Descripción del avance

Se avanzó en la implementación de corrutinas para manejar operaciones asíncronas dentro del proyecto.  
El objetivo principal es evitar que tareas como llamadas HTTP, acceso a datos o validaciones bloqueen el hilo principal de Android.

La lógica de concurrencia se ubicó principalmente en la capa de datos, manteniendo al `ViewModel` enfocado en coordinar acciones y actualizar el estado de la interfaz.

## Flujo implementado

1. La vista dispara una acción, por ejemplo, cargar información desde el backend.
2. El `ViewModel` ejecuta la acción usando `viewModelScope.launch`.
3. El `Repository` mueve las operaciones pesadas a `Dispatchers.IO`.
4. El resultado vuelve al `ViewModel`.
5. El `ViewModel` actualiza el `uiState`.
6. La vista reacciona al nuevo estado.

## Evidencia técnica

En el repositorio se agregó un dispatcher inyectable para ejecutar operaciones de entrada/salida:

```kotlin
class AlbumRepository(
    private val albumServiceAdapter: AlbumServiceAdapter = AlbumServiceAdapter(),
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO,
)
```

Las operaciones principales del repositorio se ejecutan usando `withContext(ioDispatcher)`:

```kotlin
suspend fun getAllAlbums(): List<Album>? = withContext(ioDispatcher) {
    ...
}

suspend fun getAlbum(id: Int): Album? = withContext(ioDispatcher) {
    ...
}
```

## Beneficios obtenidos

- La aplicación evita bloquear el hilo principal.
- La UI mantiene una mejor respuesta durante operaciones de red.
- La lógica de concurrencia queda encapsulada en la capa de datos.
- El dispatcher puede ser reemplazado en pruebas, facilitando la validación del comportamiento.

---

# 2. Implementación de caché

## Descripción del avance

Se agregó una estrategia de caché en memoria para almacenar temporalmente información consultada desde el backend.  
Esto permite evitar llamadas repetidas cuando los datos ya fueron cargados previamente.

La caché se centralizó en el componente `CacheManager`.

## Evidencia técnica

Se implementó una estructura basada en `LruCache` para almacenar la lista de álbumes:

```kotlin
private val albumsListCache = LruCache<String, List<Album>>(DEFAULT_CACHE_MAX_SIZE)
```

El `CacheManager` expone operaciones como:

- `getAlbumsList()`: obtiene la lista almacenada si existe en memoria.
- `putAlbumsList(albums)`: guarda la lista cargada.
- `invalidateAlbumsListCache()`: invalida la caché de la lista de álbumes.
- `clearAllCaches()`: limpia toda la caché.

Los métodos están protegidos con `@Synchronized`, lo que ayuda a evitar inconsistencias cuando hay accesos concurrentes.

## Flujo de uso

Cuando el repositorio necesita obtener información:

1. Consulta primero la caché.
2. Si los datos existen en memoria, los retorna inmediatamente.
3. Si no existen, realiza la llamada al backend.
4. Si la respuesta es exitosa, guarda el resultado en caché.
5. En futuras consultas, reutiliza la información almacenada.

## Ejemplo simplificado

```kotlin
CacheManager.getAlbumsList()?.let { cachedAlbums ->
    return@withContext cachedAlbums
}
```

Si no hay información en caché, se consulta el backend:

```kotlin
val response = albumServiceAdapter.getAlbums()

if (response.isSuccessful) {
    val albums = response.body()
    albums?.let { CacheManager.putAlbumsList(it) }
    return@withContext albums
}
```

## Beneficios obtenidos

- Se reducen llamadas innecesarias al backend.
- Mejora el tiempo de respuesta para consultas repetidas.
- Se disminuye el consumo de red.
- La experiencia de usuario se vuelve más estable y rápida.

---

# 3. Avance HU05 - Consultar listado de coleccionistas

## Historia de usuario

**HU05 - Consultar listado de coleccionistas**

Como usuario de la aplicación, quiero consultar el listado de coleccionistas para visualizar las personas registradas y acceder a su información.

## Avance realizado

Durante esta semana se avanzó en la conexión de la aplicación móvil con el backend para consumir el listado de coleccionistas.

El trabajo realizado incluye:

- Revisión del endpoint disponible en el backend.
- Preparación de la capa de servicio para consultar coleccionistas.
- Avance en la integración entre `ViewModel`, `Repository` y servicio remoto.
- Manejo inicial de estados de carga, éxito y error.
- Validación del flujo de datos desde backend hacia la UI.

## Flujo esperado

1. El usuario ingresa a la pantalla de coleccionistas.
2. La vista solicita el listado al `ViewModel`.
3. El `ViewModel` invoca al repositorio.
4. El repositorio consulta el backend.
5. La respuesta se transforma en datos del dominio.
6. La UI muestra el listado de coleccionistas.

## Estado actual

La historia se encuentra en avance.  
Ya se inició la conexión con el backend y se está validando el flujo completo de consulta para asegurar que la información pueda ser mostrada correctamente en la interfaz.

## Pendientes

- Completar la integración visual del listado.
- Validar respuesta vacía del backend.
- Manejar errores de conexión.
- Agregar pruebas para el flujo de consulta.
- Verificar navegación hacia el detalle del coleccionista, si aplica.

---

# 4. Mejora de pruebas

## Descripción del avance

Se realizaron mejoras orientadas a facilitar la validación del comportamiento de la aplicación.  
Uno de los cambios más importantes fue hacer más testeable la capa de datos mediante la inyección del dispatcher usado por las corrutinas.

## Avances realizados

- Se mejoró la separación de responsabilidades entre `ViewModel`, `Repository` y servicios.
- Se facilitó el reemplazo de dependencias en pruebas.
- Se avanzó en la validación de operaciones asíncronas.
- Se revisaron escenarios relacionados con carga correcta, error y datos en caché.

## Beneficios

- Mayor facilidad para probar corrutinas.
- Menor dependencia directa de `Dispatchers.IO` en pruebas.
- Código más mantenible.
- Mejor preparación para pruebas unitarias del repositorio y del `ViewModel`.

## Posibles escenarios de prueba

| Escenario | Resultado esperado |
|---|---|
| Existe información en caché | El repositorio retorna los datos sin llamar al backend. |
| No existe información en caché | El repositorio consulta el backend. |
| Backend responde correctamente | Los datos se retornan y se guardan en caché. |
| Backend responde con error | El estado de error se propaga al `ViewModel`. |
| La vista carga coleccionistas | El `uiState` pasa por estados de carga y éxito. |

---

# 5. Refactor del workflow

## Descripción del avance

Se realizó un refactor del workflow del proyecto con el objetivo de mejorar la estructura del proceso de integración continua.

Este ajuste busca que el proyecto tenga una base más ordenada para ejecutar validaciones automáticas, pruebas y futuros pasos de despliegue.

## Avances realizados

- Se revisó la estructura del workflow existente.
- Se organizaron pasos relacionados con instalación, compilación y pruebas.
- Se mejoró la mantenibilidad del archivo de configuración.
- Se dejó una base más clara para futuras automatizaciones.

## Beneficios

- Workflow más legible.
- Menor duplicación de pasos.
- Mejor preparación para integración continua.
- Mayor facilidad para agregar validaciones futuras.
