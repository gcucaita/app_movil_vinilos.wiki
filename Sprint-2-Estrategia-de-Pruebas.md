## Sprint 2 Estrategia de Pruebas
Consultar [aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/da_gonzalezm1_uniandes_edu_co/IQCB-X9QDCCuT5sPmv41uZXWAfpAHA6jQewbhGNf1e2X8YE?e=XgmTGu)


## Resultados de la estrategia de pruebas 

## E2E 
Para realizar estas pruebas se utilizó el API de automatización de [Espresso](https://developer.android.com/training/testing/espresso), donde se crearon pruebas de UI a la aplicación desarrollada.

## HU03
Para esta [HU03](https://github.com/gcucaita/app_movil_vinilos/issues/3) validando que se muestre correctamente en pantalla  el listado de artista. Clase de pruebas [MusicianListUiTest](https://github.com/gcucaita/app_movil_vinilos/blob/develop/app/src/androidTest/java/com/example/vinilosapp/ui/musicians/MusicianListUiTest.kt)

## HU04
Para esta [HU04](https://github.com/gcucaita/app_movil_vinilos/issues/4) validando que se muestre correctamente el detalle del artista. Clase de pruebas [CollectorListUiTest](https://github.com/gcucaita/app_movil_vinilos/blob/develop/app/src/androidTest/java/com/example/vinilosapp/ui/musicians/MusicianDetailUiTest.kt)

## HU05
Para esta [HU05](https://github.com/gcucaita/app_movil_vinilos/issues/5) validando que se muestre correctamente en pantalla  el listado de coleccionistas. Clase de pruebas [MusicianListUiTest](https://github.com/gcucaita/app_movil_vinilos/blob/develop/app/src/androidTest/java/com/example/vinilosapp/ui/collectors/CollectorListUiTest.kt)
Reporte 
# Reporte Espresso

- Proyecto: `:app`
- Dispositivo: `moto g(60)s - 12`
- Fecha: `2026-05-10T19:43:10`
- Total: **14**
- Exitosas: **14**
- Fallas: **0**
- Omitidas: **0**
- Duracion total: **21.914s**

## Resultado por prueba

| Clase | Prueba | Estado | Tiempo |
|---|---|---|---:|
| `com.example.vinilosapp.ExampleInstrumentedTest` | `useAppContext` | OK | 0.024s |
| `com.example.vinilosapp.ui.albums.detail.AlbumDetailUiTest` | `hidesTracklistWhenAlbumHasNoTracks` | OK | 0.997s |
| `com.example.vinilosapp.ui.albums.detail.AlbumDetailUiTest` | `showsAlbumMetadataAndTracklist` | OK | 1.312s |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `opensAlbumDetailWhenAnAlbumIsTapped` | OK | 0.955s |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `retriesLoadWhenRefreshIsTappedAfterAnError` | OK | 4.591s |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `displaysAlbumsLoadedFromApi` | OK | 1.188s |
| `com.example.vinilosapp.ui.collectors.CollectorListUiTest` | `showsErrorWhenApiFails` | OK | 4.647s |
| `com.example.vinilosapp.ui.collectors.CollectorListUiTest` | `displaysCollectorListLoadedFromApi` | OK | 1.116s |
| `com.example.vinilosapp.ui.collectors.CollectorListUiTest` | `filtersCollectorsByName` | OK | 0.930s |
| `com.example.vinilosapp.ui.musicians.MusicianDetailUiTest` | `showsMusicianNameAndDescription` | OK | 0.470s |
| `com.example.vinilosapp.ui.musicians.MusicianDetailUiTest` | `showsScrollViewWhenDataLoads` | OK | 0.752s |
| `com.example.vinilosapp.ui.musicians.MusicianListUiTest` | `showsErrorWhenApiFails` | OK | 0.723s |
| `com.example.vinilosapp.ui.musicians.MusicianListUiTest` | `filtersMusiciansByName` | OK | 0.777s |
| `com.example.vinilosapp.ui.musicians.MusicianListUiTest` | `displaysMusicianListLoadedFromApi` | OK | 0.555s |

## Manuales Exploratorias
Para las pruebas manuales se creó el excel [Inventario de pruebas.xls](https://uniandes-my.sharepoint.com/:x:/g/personal/da_gonzalezm1_uniandes_edu_co/IQC416vo2n7cQ4k2XeGWd5YOAZ5HQgr0vna3u1NyYUGiTMI?e=5sejhY) donde se evidencia la ejecución de las pruebas con la respectiva evidencia.


## Perfilamiento 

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

