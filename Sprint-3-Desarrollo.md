Sprint 3 Desarrollo
# Desarrollo  Sprint 3

## Objetivo de la semana

Ajustar temas de accesibilidad para que el aplicativo cumpla con el estándar WCAG, mejorando su accesibilidad y usabilidad, además se hizo la implementación de las HU:
- HU06 - Consultar la información detallada de coleccionista
- HU07 - Crear un álbum
- HU08 - Asociar tracks con un álbum
---

## Avances principales

Frente de trabajo | Estado | Descripción
-- | -- | --
HU06 - Detalle de coleccionista | Completado | Se implementó la pantalla de detalle con información del coleccionista y sus álbumes asociados.
HU07 - Crear álbum | Completado | Se implementó el formulario de creación de álbum con validaciones, conexión al backend y asociación de performer.
HU08 - Asociar tracks con un álbum | Completado | Se implementó una pantalla independiente para agregar tracks a un álbum existente.
Accesibilidad | Completado | Se realizó análisis con Accessibility Scanner y se aplicaron mejoras sobre las pantallas principales bajo el estándar WCAG 2.1.
Perfilamiento | Completado | Se realizó análisis de rendimiento con Android Profiler sobre memoria, CPU y red.
Pruebas unitarias | Estabilizado | Se actualizaron los fakes de prueba para implementar el nuevo método addPerformerToAlbum.


# 1. HU06 - Consultar la información detallada de coleccionista

## Historia de usuario

Como usuario de la aplicación, quiero consultar la información detallada de un coleccionista para conocer sus datos y los álbumes que tiene en su colección.

## Implementación

Se creó la pantalla de detalle de coleccionista siguiendo el patrón MVVM, conectada al endpoint `GET /collectors/{id}` del backend.

### Flujo implementado

1. El usuario selecciona un coleccionista desde el listado.
2. La vista recibe el `collectorId` y lo pasa al `ViewModel`.
3. El `ViewModel` invoca al repositorio.
4. El repositorio ejecuta `GET /collectors/{id}` en `Dispatchers.IO`.
5. El resultado se transforma en datos del dominio.
6. La UI muestra nombre, teléfono, email y álbumes asociados al coleccionista.

### Estados de UI manejados

| Estado | Comportamiento |
|---|---|
| Loading | Se muestra un indicador de carga. |
| Success | Se muestra la información del coleccionista. |
| Error | Se muestra un mensaje de error al usuario. |

---

# 2. HU07 - Crear un álbum

## Historia de usuario

Como usuario de la aplicación, quiero registrar un nuevo álbum con su información básica para que quede disponible en el catálogo.

## Implementación

Se creó `CreateAlbumActivity` siguiendo el patrón MVVM. El formulario incluye los campos nombre, artista, fecha de lanzamiento, género, sello discográfico, descripción y URL de portada.

### Flujo implementado

1. El usuario completa el formulario y selecciona un artista del Spinner.
2. La vista invoca `viewModel.createAlbum(request, performerId)`.
3. El `ViewModel` valida los campos antes de enviar.
4. El `Repository` ejecuta `POST /albums` en `Dispatchers.IO`.
5. Si el álbum se crea exitosamente, se ejecuta `POST /albums/{id}/performers/{performerId}`.
6. El `ViewModel` actualiza el `uiState` a `Success`.
7. La vista muestra confirmación y habilita la navegación a agregar tracks.

### Validaciones implementadas

```kotlin
private fun validate(request: CreateAlbumRequest): CreateAlbumValidationErrors {
    return CreateAlbumValidationErrors(
        name = if (request.name.isBlank()) "El nombre es requerido" else null,
        cover = if (request.cover.isBlank()) "La URL de la portada es requerida" else null,
        releaseDate =
            if (request.releaseDate.isBlank()) "La fecha es requerida"
            else if (!request.releaseDate.matches(Regex("\\d{4}-\\d{2}-\\d{2}")))
                "Formato inválido (YYYY-MM-DD)"
            else null,
        description = if (request.description.isBlank()) "La descripción es requerida" else null,
        genre = if (request.genre.isBlank()) "El género es requerido" else null,
        recordLabel = if (request.recordLabel.isBlank()) "El sello es requerido" else null
    )
}
```

### Asociación de performers

Se detectó que la API maneja músicos y bandas en endpoints separados. Se unificaron en el Spinner cargando ambos:

```kotlin
fun loadMusicians() {
    viewModelScope.launch {
        val musicians = musicianRepository.getAllMusicians() ?: emptyList()
        val bands = musicianRepository.getAllBands() ?: emptyList()
        _performers.value = musicians + bands
    }
}
```

La asociación al álbum se ejecuta automáticamente tras la creación:

```kotlin
if (performerId != null) {
    albumRepository.addPerformerToAlbum(result.id, performerId)
}
```

### Endpoint agregado

```kotlin
@POST("albums/{albumId}/performers/{performerId}")
suspend fun addPerformerToAlbum(
    @Path("albumId") albumId: Int,
    @Path("performerId") performerId: Int
): Response<Album>
```

---

# 3. HU08 - Asociar tracks con un álbum

## Historia de usuario

Como usuario de la aplicación, quiero agregar tracks a un álbum existente para registrar su contenido musical.

## Implementación

Se creó `AddTrackActivity` como pantalla independiente. Se accede desde el detalle del álbum mediante el botón **+ AGREGAR TRACKS**.

### Flujo implementado

1. El usuario abre el detalle de un álbum.
2. Presiona **+ AGREGAR TRACKS**.
3. Se abre `AddTrackActivity` con el `albumId` como parámetro.
4. El usuario ingresa nombre y duración del track.
5. La vista invoca `viewModel.addTrack(name, duration)`.
6. El `ViewModel` ejecuta `POST /albums/{id}/tracks`.
7. El track aparece en la lista acumulada de la pantalla.

### Decisión de diseño

Se separó la funcionalidad de agregar tracks de la pantalla de crear álbum para mantener responsabilidades claras y permitir agregar tracks a cualquier álbum existente, no solo a uno recién creado.

### Reutilización del ViewModel

`AddTrackActivity` reutiliza `CreateAlbumViewModel` asignando directamente el `albumId` recibido:

```kotlin
viewModel.createdAlbumId = albumId
```

---

# 4. Reporte de accesibilidad
[Reporte de accesibilidad antes de las correcciones](https://uniandes-my.sharepoint.com/:f:/g/personal/da_gonzalezm1_uniandes_edu_co/IgB7Tw0IidWwR6denti5QqeKATh_rk4O2i0WSA2HKKQDvUk?e=c5HOIy)
[Reporte de accesibilidad después de las correcciones](https://uniandes-my.sharepoint.com/:f:/g/personal/da_gonzalezm1_uniandes_edu_co/IgABtWV9LhayTZrP-lV2WGHdAUh-IZ2LnqfiO8lGSKz2ryE?e=XbnZq5)
## Descripción

Se realizó un análisis de accesibilidad sobre las pantallas principales de la aplicación usando **Accessibility Scanner** de Google y revisión manual contra los criterios **WCAG 2.1**.

## Pantallas analizadas

- Lista de álbumes (`MainActivity`)
- Detalle de álbum (`AlbumDetailActivity`)
- Crear álbum (`CreateAlbumActivity`)
- Agregar tracks (`AddTrackActivity`)
- Lista de coleccionistas (`CollectorListActivity`)
- Detalle de coleccionista (`CollectorDetailActivity`)

**Herramienta:** Accessibility Scanner (Google)  
**Fecha:** Mayo 2026  
**Versión:** Sprint 3  

---

## Metodología

Se ejecutó Accessibility Scanner sobre las pantallas principales 
de la aplicación. Los hallazgos se agruparon por categoría para 
facilitar el análisis y la trazabilidad de las mejoras aplicadas.

### Pantallas analizadas
- Lista de álbumes
- Detalle de álbum
- Crear álbum
- Agregar tracks
- Lista de artistas
- Lista de coleccionistas
- Detalle de coleccionista

---

## Categorías de hallazgos
## Reporte de accesibilidad y calidad UI (Android)

---

### 1. Tamaño de texto

**Descripción del hallazgo:**  
El análisis detectó textos con tamaños reducidos en etiquetas secundarias, metadatos y componentes como chips y listados. Esto puede afectar la legibilidad en dispositivos con configuraciones de accesibilidad aumentada.

**Decisión tomada:**  
No se realizaron cambios en los tamaños visuales para mantener la consistencia del diseño. Sin embargo, toda la aplicación utiliza la unidad `sp` en lugar de `dp`, lo que permite la escalabilidad automática del texto según la configuración del sistema operativo.

**Resultado:**  
Se mantiene compatibilidad con ajustes de accesibilidad de Android sin modificar la jerarquía visual definida.

---

### 2. Descripciones de contenido en imágenes

**Descripción del hallazgo:**  
Algunas imágenes de portada de álbumes y perfiles de usuarios no contaban con `contentDescription`, limitando la interpretación por lectores de pantalla.

**Mejora aplicada:**

```kotlin
coverImage.contentDescription = "Portada de ${album.name}"
```
Resultado:
Mejora en la accesibilidad para usuarios que utilizan TalkBack u otros lectores de pantalla.
### 3. Elementos interactivos sin descripción accesible
**Descripción del hallazgo:**  
Se identificaron elementos interactivos sin contentDescription, incluyendo botones flotantes y controles de filtrado.
**Mejora aplicada:**
```kotlin
android:contentDescription="Crear nuevo álbum"
```
**Resultado**: 
Los controles ahora son interpretables por tecnologías de asistencia. 

### 4. Contraste de texto
**Descripción del hallazgo:**  
Se detectaron textos secundarios con contraste insuficiente respecto al fondo oscuro, especialmente en metadatos y etiquetas auxiliares.
**Mejora aplicada:** 
 Se ajustaron los colores para mejorar el contraste 
**Resultado**:
Se mejora la legibilidad en condiciones de baja iluminación y usuarios con baja visión.

### 5. Campos de formulario sin etiqueta accesible
**Descripción del hallazgo:**
Los campos EditText dependían únicamente del hint, el cual no es persistente ni siempre interpretado correctamente por lectores de pantalla.
**Mejora aplicada:**
<TextView
    android:id="@+id/labelAlbumName"
    android:labelFor="@id/etAlbumName"
    android:text="ALBUM NAME"/>
**Resultado:**
Mejora significativa en la navegación por formularios mediante accesibilidad.

# 5. Perfilamiento

## Descripción

Se utilizó **Android Profiler** integrado en Android Studio para analizar el comportamiento de la aplicación en tiempo de ejecución sobre tres dimensiones: memoria, CPU y red.

## Memoria

Se verificó que la aplicación no presenta fugas de memoria durante la navegación entre pantallas. El uso de `LruCache` en `CacheManager` limita el crecimiento del heap.

### Micro-optimizaciones aplicadas

| Optimización | Descripción |
|---|---|
| `setHasFixedSize(true)` | Evita recálculos innecesarios en el `RecyclerView` de álbumes. |
| `isNestedScrollingEnabled = false` | Reduce trabajo de medición en listas anidadas. |
| Caché con `LruCache` | Evita instanciar listas duplicadas al rotar pantalla o volver a una vista. |
| `DiffUtil` en el adapter | Solo actualiza los ítems que cambiaron, evitando redraws completos. |

## CPU

Las operaciones de red no generan picos en el hilo principal gracias al uso de `withContext(Dispatchers.IO)` en los repositorios, manteniendo el hilo principal libre para actualizar la UI.

## Red

La caché reduce efectivamente las llamadas al backend. Al navegar a una pantalla ya visitada, el repositorio retorna datos desde memoria sin generar tráfico adicional.

### Escenarios validados

| Escenario | Resultado |
|---|---|
| Primera carga de álbumes | Llamada al backend ejecutada correctamente. |
| Segunda carga sin invalidar caché | Datos desde memoria, sin llamada HTTP. |
| Carga tras invalidar caché | Nueva llamada al backend ejecutada. |
| Creación de álbum | Caché invalidada automáticamente. |

## Buenas prácticas para evitar ANRs

- Todas las operaciones de red se ejecutan en `Dispatchers.IO`.
- El hilo principal solo actualiza la UI al observar `LiveData`.
- Se usa `viewModelScope` para cancelar corrutinas automáticamente al destruir el `ViewModel`.

---

# 6. Estabilización de pruebas

## Descripción

Al agregar `addPerformerToAlbum` al `VinilosApiService`, todos los fakes de prueba que implementan la interfaz dejaron de compilar. Se actualizaron para incluir la implementación del nuevo método.

## Corrección aplicada

En cada clase `FakeVinilosApiService` y `FakeApi` de los archivos de test:

```kotlin
override suspend fun addPerformerToAlbum(
    albumId: Int,
    performerId: Int
): Response<Album> {
    return Response.success(null)
}
```

## Archivos actualizados

- `CollectorRepositoryTest.kt`
- `MusicianRepositoryTest.kt`
- `CollectorServiceAdapterTest.kt`
- `MusicianServiceAdapterTest.kt`
- `AlbumDetailViewModelTest.kt`
- `AlbumListViewModelTest.kt`
- `CollectorListViewModelTest.kt`
- `MusicianDetailViewModelTest.kt`
- `MusicianListViewModelTest.kt`