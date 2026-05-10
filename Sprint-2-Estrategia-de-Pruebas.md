## Sprint 2 Estrategia de Pruebas
Consultar [aquí](https://uniandes-my.sharepoint.com/:w:/g/personal/da_gonzalezm1_uniandes_edu_co/IQCB-X9QDCCuT5sPmv41uZXWAfpAHA6jQewbhGNf1e2X8YE?e=XgmTGu)


## Resultados de la estrategia de pruebas 

## E2E 
Para realizar estas pruebas se utilizó el API de automatización de [Espresso](https://developer.android.com/training/testing/espresso), donde se crearon pruebas de UI a la aplicación desarrollada.

## HU01
Para esta [HU01](https://github.com/gcucaita/app_movil_vinilos/issues/1) validando que se muestre correctamente en pantalla  el listado de albums. Clase de pruebas [AlbumListUiTest](https://github.com/gcucaita/app_movil_vinilos/blob/develop/app/src/androidTest/java/com/example/vinilosapp/ui/albums/list/AlbumListUiTest.kt)

## HU02
Para esta [HU02](https://github.com/gcucaita/app_movil_vinilos/issues/2) validando que se muestre correctamente el de talle del album. Clase de pruebas [AlbumListUiTest](https://github.com/gcucaita/app_movil_vinilos/blob/develop/app/src/androidTest/java/com/example/vinilosapp/ui/albums/detail/AlbumDetailUiTest.kt)
Reporte 

# Reporte Espresso

- Proyecto: `:app`
- Dispositivo: `moto g(60)s - 12`
- Fecha: `2026-04-26T22:42:18`
- Total: **6**
- Exitosas: **6**
- Fallas: **0**
- Omitidas: **0**
- Duracion total: **6.889s**

## Resultado por prueba

| Clase | Prueba | Estado | Tiempo |
|---|---|---|---:|
| `com.example.vinilosapp.ExampleInstrumentedTest` | `useAppContext` | OK | 0.052s |
| `com.example.vinilosapp.ui.albums.detail.AlbumDetailUiTest` | `hidesTracklistWhenAlbumHasNoTracks` | OK | 0.439s |
| `com.example.vinilosapp.ui.albums.detail.AlbumDetailUiTest` | `showsAlbumMetadataAndTracklist` | OK | 0.466s |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `opensAlbumDetailWhenAnAlbumIsTapped` | OK | 0.617s |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `retriesLoadWhenRefreshIsTappedAfterAnError` | OK | 0.674s |
| `com.example.vinilosapp.ui.albums.list.AlbumListUiTest` | `displaysAlbumsLoadedFromApi` | OK | 0.395s |

## Manuales Exploratorias
Para las pruebas manuales se creó el excel [Inventario de pruebas.xls](https://uniandes-my.sharepoint.com/:x:/g/personal/da_gonzalezm1_uniandes_edu_co/IQC416vo2n7cQ4k2XeGWd5YOAZ5HQgr0vna3u1NyYUGiTMI?e=5sejhY) donde se evidencia la ejecución de las pruebas con la respectiva evidencia.

