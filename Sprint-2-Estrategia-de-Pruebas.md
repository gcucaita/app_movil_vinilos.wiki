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

