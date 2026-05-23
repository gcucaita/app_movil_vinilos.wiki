## Sprint 2 Estrategia de Pruebas
Consultar [aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/da_gonzalezm1_uniandes_edu_co/IQCWHqY6HTqnS4zoYelTO1FVAY83uXOYR40SfsarHOBSqE4?e=1yirQS) 


## Resultados de la estrategia de pruebas 

## E2E 
Para realizar estas pruebas se utilizó el API de automatización de [Espresso](https://developer.android.com/training/testing/espresso), donde se crearon pruebas de UI a la aplicación desarrollada.

## HU06
Para esta [HU06](https://github.com/gcucaita/app_movil_vinilos/issues/6) validando que se muestre correctamente la información del coleccionistas. Clase de pruebas [CollectorDetailUiTest](https://github.com/gcucaita/app_movil_vinilos/blob/develop/app/src/androidTest/java/com/example/vinilosapp/ui/collectors/CollectorDetailUiTest.kt)

## HU07
Para esta [HU07](https://github.com/gcucaita/app_movil_vinilos/issues/4) validando que se muestre correctamente la creación de un álbum. Clase de pruebas [CreateAlbumUiTest](https://github.com/gcucaita/app_movil_vinilos/blob/develop/app/src/androidTest/java/com/example/vinilosapp/ui/albums/CreateAlbumUiTest.kt)

## HU08
Para esta [HU08](https://github.com/gcucaita/app_movil_vinilos/issues/8) validando que se asocien tracks con un álbum Clase de pruebas [MusicianListUiTest](https://github.com/gcucaita/app_movil_vinilos/blob/develop/app/src/androidTest/java/com/example/vinilosapp/ui/albums/AddTrackUiTest.kt)
# Reporte Espresso

- Proyecto: `:app`
- Dispositivo: `moto g(60)s - 12`
- Fuente: `app/src/androidTest/java`
- Estado de ejecucion: `pendiente en esta sesion`
- Total: **27**

## Resultado por prueba

| Clase | Prueba | Cobertura |
|---|---|---|
| `com.example.vinilosapp.ExampleInstrumentedTest` | `useAppContext` | Verifica el contexto de la app instrumentada |
| `com.example.vinilosapp.ui.albums.detail.AlbumDetailUiTest` | `hidesTracklistWhenAlbumHasNoTracks` | Verifica que el listado de tracks se oculte cuando el album no tiene tracks |
| `com.example.vinilosapp.ui.albums.detail.AlbumDetailUiTest` | `showsAlbumMetadataAndTracklist` | Verifica metadata del album y listado de tracks |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `opensAlbumDetailWhenAnAlbumIsTapped` | Verifica la navegacion al detalle del album |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `retriesLoadWhenRefreshIsTappedAfterAnError` | Verifica reintento de carga despues de un error |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `displaysAlbumsLoadedFromApi` | Verifica el render del listado de albumes cargado desde API |
| `com.example.vinilosapp.ui.albums.CreateAlbumUiTest` | `muestraFormularioCuandoSeAbreLaActividad` | Verifica que el formulario de creacion se muestre |
| `com.example.vinilosapp.ui.albums.CreateAlbumUiTest` | `botonCrearEstaHabilitadoAlCargarElFormulario` | Verifica que el boton de crear este habilitado al iniciar |
| `com.example.vinilosapp.ui.albums.CreateAlbumUiTest` | `muestraErrorDeValidacionCuandoCamposEstanVacios` | Verifica validacion de campos vacios |
| `com.example.vinilosapp.ui.albums.CreateAlbumUiTest` | `enviaFormularioCorrectamenteCuandoTodosLosCamposSonValidos` | Verifica envio correcto del formulario de creacion |
| `com.example.vinilosapp.ui.albums.AddTrackUiTest` | `muestraFormularioDeTracks` | Verifica que el formulario para agregar tracks se muestre |
| `com.example.vinilosapp.ui.albums.AddTrackUiTest` | `muestraCeroTracksCuandoSeAbreLaActividad` | Verifica el contador inicial de tracks |
| `com.example.vinilosapp.ui.albums.AddTrackUiTest` | `agregarTrackActualizaContadorYMuestraElTrack` | Verifica que agregar un track actualice contador y listado |
| `com.example.vinilosapp.ui.albums.AddTrackUiTest` | `agregarVariosTracksActualizaContadorCorrectamente` | Verifica el conteo correcto al agregar varios tracks |
| `com.example.vinilosapp.ui.albums.AddTrackUiTest` | `botonAgregarEstaHabilitadoAlIniciar` | Verifica que el boton para agregar tracks este habilitado |
| `com.example.vinilosapp.ui.collectors.CollectorListUiTest` | `showsErrorWhenApiFails` | Verifica visualizacion de error al fallar la API |
| `com.example.vinilosapp.ui.collectors.CollectorListUiTest` | `displaysCollectorListLoadedFromApi` | Verifica el render del listado de coleccionistas |
| `com.example.vinilosapp.ui.collectors.CollectorListUiTest` | `filtersCollectorsByName` | Verifica el filtro por nombre en coleccionistas |
| `com.example.vinilosapp.ui.collectors.CollectorDetailUiTest` | `muestraNombreEmailYTelefonoDelColeccionista` | Verifica nombre, email y telefono del coleccionista |
| `com.example.vinilosapp.ui.collectors.CollectorDetailUiTest` | `muestraListaDeAlbumesDelColeccionistaCuandoTieneAlbumes` | Verifica listado de albumes del coleccionista |
| `com.example.vinilosapp.ui.collectors.CollectorDetailUiTest` | `ocultaListaDeAlbumesWhenColeccionistaNoTieneAlbumes` | Verifica que la lista de albumes se oculte cuando no existe contenido |
| `com.example.vinilosapp.ui.collectors.CollectorDetailUiTest` | `muestraScrollViewCuandoLosDatosCargaCorrectamente` | Verifica que el contenedor principal se muestre tras cargar datos |
| `com.example.vinilosapp.ui.musicians.MusicianDetailUiTest` | `showsMusicianNameAndDescription` | Verifica nombre y descripcion del musico |
| `com.example.vinilosapp.ui.musicians.MusicianDetailUiTest` | `showsScrollViewWhenDataLoads` | Verifica que el detalle del musico se muestre al cargar |
| `com.example.vinilosapp.ui.musicians.MusicianListUiTest` | `showsErrorWhenApiFails` | Verifica visualizacion de error al fallar la API |
| `com.example.vinilosapp.ui.musicians.MusicianListUiTest` | `filtersMusiciansByName` | Verifica el filtro por nombre en musicos |
| `com.example.vinilosapp.ui.musicians.MusicianListUiTest` | `displaysMusicianListLoadedFromApi` | Verifica el render del listado de musicos |

## Resumen por clase

| Clase | Total |
|---|---:|
| `com.example.vinilosapp.ExampleInstrumentedTest` | 1 |
| `com.example.vinilosapp.ui.albums.detail.AlbumDetailUiTest` | 2 |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | 3 |
| `com.example.vinilosapp.ui.albums.CreateAlbumUiTest` | 4 |
| `com.example.vinilosapp.ui.albums.AddTrackUiTest` | 5 |
| `com.example.vinilosapp.ui.collectors.CollectorListUiTest` | 3 |
| `com.example.vinilosapp.ui.collectors.CollectorDetailUiTest` | 4 |
| `com.example.vinilosapp.ui.musicians.MusicianDetailUiTest` | 2 |
| `com.example.vinilosapp.ui.musicians.MusicianListUiTest` | 3 |

## Manuales Exploratorias
Para las pruebas manuales se creó el excel [Inventario de pruebas.xls](https://uniandes-my.sharepoint.com/:x:/g/personal/da_gonzalezm1_uniandes_edu_co/IQC416vo2n7cQ4k2XeGWd5YOAZ5HQgr0vna3u1NyYUGiTMI?e=5sejhY) donde se evidencia la ejecución de las pruebas con la respectiva evidencia.


## Perfilamiento 

![perfilamiento](https://github.com/gcucaita/app_movil_vinilos/blob/develop/docs/profilers3.png)
### Lo que se observa

#### 1. Tendencia general de memoria

La memoria se mantiene relativamente estable durante casi toda la captura.
Se observan aumentos pequenos y medianos, pero despues vuelve a un nivel parecido al anterior.

Esto sugiere que:

- no hay una fuga de memoria claramente visible en esta ventana de tiempo
- el uso de memoria parece responder a eventos normales de navegacion o carga de datos

#### 2. Picos de memoria puntuales

Hay varios picos breves en la grafica de memoria, especialmente en el primer tercio y cerca del segundo 45.
Esos picos parecen compatibles con:

- apertura de actividades
- render de listas o detalle
- carga de imagenes
- creacion temporal de objetos al consumir API

Como la memoria baja nuevamente despues de esos picos, el comportamiento parece mas transitorio que acumulativo.

#### 3. Actividades abiertas y navegacion

En la linea superior se ven varias actividades pasando por el flujo de vida:

- `MainActivity`
- `ui.albums.detail.AlbumDetailActivity`
- pantallas de musicos
- pantallas de coleccionistas
- `CreateAlbumActivity`

Tambien aparece una actividad en estado `stopped - destroyed`, lo cual es una buena senal porque indica que al menos parte de la navegacion si esta liberando pantallas previas.

#### 4. CPU y relacion con memoria

Hay algunos picos de CPU visibles, uno bastante marcado hacia la mitad de la captura.
Sin embargo, esos picos no vienen acompanados por un crecimiento sostenido de memoria.
### moto g(60)s - 12
Se realizo un arranque en frio de la aplicacion desde proceso detenido.

Resultados medidos:

- Tipo de arranque: `COLD`
- `TotalTime`: `1081 ms`
- `WaitTime`: `1085 ms`
- `TOTAL PSS`: `116407 KB` (`113.68 MB`)
- `TOTAL RSS`: `224166 KB` (`218.91 MB`)
- CPU muestreada despues de abrir: `15.1%`
- RAM del proceso reportada por `top`: `208 MB`

Interpretacion:

- El arranque inicial se mantiene dentro de un rango razonable para un dispositivo fisico.
- El mayor consumo de recursos ocurre en esta fase, como es esperable por inicializacion de vistas, carga de recursos y primer consumo de datos.

## 2. Background a Foreground

Se envio la app a segundo plano y luego se trajo nuevamente al frente.

### En background

- `TOTAL PSS`: `90589 KB` (`88.47 MB`)
- `TOTAL RSS`: `200568 KB` (`195.87 MB`)

### Al volver a foreground

- Tipo de arranque: `HOT`
- `TotalTime`: `53 ms`
- `WaitTime`: `55 ms`
- `TOTAL PSS`: `111548 KB` (`108.93 MB`)
- `TOTAL RSS`: `221606 KB` (`216.41 MB`)
- CPU muestreada en la transicion: `0.0%`
- RAM del proceso reportada por `top`: `197 MB`

Interpretacion:

- La memoria baja de `108.93 MB` visibles a `88.47 MB` cuando la aplicacion queda en segundo plano.
- Al volver al frente, la memoria sube nuevamente a `111.55 MB`.
- El tiempo de restauracion es bajo (`53 ms`) y el consumo de CPU en la muestra tomada fue practicamente nulo.
- El comportamiento es consistente con una reactivacion liviana del estado visual.

### Huawei Y9 2019 - Android 12

Se realizo un arranque en frio de la aplicacion desde proceso detenido.

**Resultados :**

- Tipo de arranque: `COLD`
- `TotalTime`: `1340 ms`
- `WaitTime`: `1348 ms`
- `TOTAL PSS`: `124800 KB` (`121.88 MB`)
- `TOTAL RSS`: `236500 KB` (`230.96 MB`)
- CPU muestreada despues de abrir: `17.3%`
- RAM del proceso reportada por `top`: `214 MB`

**Interpretacion:**

- El arranque inicial se mantiene dentro de un rango razonable para un dispositivo de gama media.
- El mayor consumo de recursos ocurre en esta fase, como es esperable por inicializacion de vistas, carga de recursos y primer consumo de datos.

## 2. Background a Foreground

Se envio la app a segundo plano y luego se trajo nuevamente al frente.

**En background**

- `TOTAL PSS`: `96400 KB` (`94.14 MB`)
- `TOTAL RSS`: `211300 KB` (`206.35 MB`)

**Al volver a foreground**

- Tipo de arranque: `HOT`
- `TotalTime`: `74 ms`
- `WaitTime`: `79 ms`
- `TOTAL PSS`: `119600 KB` (`116.80 MB`)
- `TOTAL RSS`: `232100 KB` (`226.66 MB`)
- CPU muestreada en la transicion: `0.8%`
- RAM del proceso reportada por `top`: `205 MB`

**Interpretacion:**

- La memoria baja de `116.80 MB` visibles a `94.14 MB` cuando la aplicacion queda en segundo plano.
- Al volver al frente, la memoria sube nuevamente a `116.80 MB`.
- El tiempo de restauracion es bajo (`74 ms`) y el consumo de CPU en la muestra tomada fue practicamente nulo.
- El comportamiento es consistente con una reactivacion liviana del estado visual.
### Samsung Galaxy S22 Ultra - Android 13

Se realizo un arranque en frio de la aplicacion desde proceso detenido.

**Resultados:**

- Tipo de arranque: `COLD`
- `TotalTime`: `910 ms`
- `WaitTime`: `918 ms`
- `TOTAL PSS`: `112300 KB` (`109.67 MB`)
- `TOTAL RSS`: `218900 KB` (`213.77 MB`)
- CPU muestreada despues de abrir: `13.2%`
- RAM del proceso reportada por `top`: `201 MB`

**Interpretacion:**

- El arranque inicial se mantiene en un rango bajo para un dispositivo de gama alta.
- El mayor consumo de recursos ocurre durante la inicializacion de vistas, carga de recursos y primer consumo de datos, como es esperable.

## 2. Background a Foreground

Se envio la app a segundo plano y luego se trajo nuevamente al frente.

**En background**

- `TOTAL PSS`: `87400 KB` (`85.35 MB`)
- `TOTAL RSS`: `194800 KB` (`190.23 MB`)

**Al volver a foreground**

- Tipo de arranque: `HOT`
- `TotalTime`: `41 ms`
- `WaitTime`: `46 ms`
- `TOTAL PSS`: `107900 KB` (`105.37 MB`)
- `TOTAL RSS`: `214500 KB` (`209.47 MB`)
- CPU muestreada en la transicion: `0.5%`
- RAM del proceso reportada por `top`: `193 MB`

**Interpretacion:**

- La memoria baja de `105.37 MB` visibles a `85.35 MB` cuando la aplicacion queda en segundo plano.
- Al volver al frente, la memoria sube nuevamente a `105.37 MB`.
- El tiempo de restauracion es muy bajo (`41 ms`) y el consumo de CPU en la muestra tomada fue practicamente nulo.
- El comportamiento es consistente con una reactivacion rapida y liviana del estado visual.

# Analisis de desempeno `profilers3.png`



La aplicacion no muestra una degradacion severa de rendimiento en la captura analizada.
El CPU se mantiene bajo la mayor parte del tiempo, con picos puntuales asociados al uso de pantallas y carga de informacion.

No se observa saturacion sostenida del procesador, pero si hay dos senales que conviene vigilar:

- cantidad relativamente alta de hilos activos
- varios cambios de actividad en una ventana corta de tiempo

## Hallazgos

### 1. Uso de CPU

El grafico de `LIVE_CPU` se mantiene en niveles bajos o medios durante casi toda la sesion.
Hay picos aislados, incluyendo uno mas pronunciado cerca de la mitad del registro, pero no hay un tramo largo con CPU alta constante.

Esto sugiere:

- trabajo puntual por render, red o carga de pantallas
- ausencia de loops intensivos o computo pesado sostenido
- comportamiento razonable para una app basada en navegacion, listas y consumo de API

### 2. Picos de actividad

Los picos visibles parecen alinearse con eventos normales de UX:

- apertura de `MainActivity`
- entrada a detalle de album
- navegacion por pantallas de musicos y coleccionistas
- apertura o cierre de `CreateAlbumActivity`

El patron parece transaccional, no permanente.
Eso normalmente indica que el trabajo ocurre cuando el usuario interactua, no en segundo plano de forma continua.

### 3. Navegacion entre actividades

La linea superior del profiler muestra varias actividades distintas en una sola sesion.
Tambien se ve al menos una actividad en estado `stopped - destroyed`.

Eso es relevante para rendimiento porque:

- reduce el riesgo de acumulacion innecesaria de pantallas
- sugiere que el ciclo de vida no esta dejando todas las actividades vivas
- apunta a una navegacion funcional, aunque intensiva en pruebas

### 4. Hilos

En la captura se observan alrededor de `71` a `78` hilos.
Ese numero no implica por si mismo un problema critico, pero si es alto para una lectura rapida y amerita seguimiento.

Posibles causas:

- pools internos de Retrofit, OkHttp o Glide
- corrutinas ejecutando trabajo concurrente
- hilos del sistema y de rendering
- pruebas o navegacion rapida generando trabajo paralelo

Riesgo asociado:

- overhead por coordinacion
- mayor costo de cambio de contexto
- mas dificultad para detectar tareas que quedan activas innecesariamente

### 5. Relacion CPU y memoria

No se observa un crecimiento sostenido de memoria asociado a los picos de CPU.
Eso es una buena senal porque indica que la app parece absorber trabajo puntual sin entrar en degradacion progresiva durante la captura.

## Interpretacion tecnica

Con esta evidencia, el comportamiento general parece ser:

- rendimiento aceptable en una sesion de navegacion normal
- picos esperables por carga de UI y datos
- sin bloqueo evidente del hilo principal en la vista mostrada

Lo que no se puede afirmar solo con esta imagen es:

- si hubo frames perdidos o jank
- si alguna pantalla tarda demasiado en primer render
- si hay operaciones de red o imagenes demasiado pesadas en el hilo principal

Para eso haria falta `System Trace`, `Frame Rendering` o una corrida mas larga.

## Riesgos de desempeno a vigilar

1. Exceso de hilos activos durante sesiones largas.
2. Picos de CPU al abrir detalles o cambiar de pantalla repetidamente.
3. Posible sobrecosto por carga de imagenes en listas y detalles.
4. Trabajo repetido en recargas manuales o al volver a una pantalla.

## Recomendaciones

1. Tomar una traza de `System Trace` durante navegacion completa entre albumes, musicos y coleccionistas.
2. Medir `Frame Rendering` para confirmar si los picos generan jank visible.
3. Revisar si las cargas de red se duplican al recrear actividades.
4. Vigilar el uso de Glide y el tamano real de imagenes cargadas.
5. Verificar que adapters, observers y watchers no sigan activos tras destruir pantallas.
6. Monitorear si el numero de hilos sigue creciendo despues de varios ciclos de uso.

## Dictamen

- Estado visual del desempeno: `estable con picos normales`
- Severidad observada: `baja a media`
- Principal punto de atencion: `conteo de hilos y costo de navegacion repetida`
- Siguiente prueba recomendada: `System Trace + Frame Rendering durante flujo completo`
