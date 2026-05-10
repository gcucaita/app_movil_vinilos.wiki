# Sprint 2

## Objetivo del sprint

Ampliar las funcionalidades de consulta de la aplicación implementando los flujos relacionados con artistas y coleccionistas, fortaleciendo la navegación y la cobertura funcional del sistema.

## Historias incluidas

- HU03 - Consultar el listado de artistas
- HU04 - Consultar la información detallada de un artista
- HU05 - Consultar listado de coleccionistas

## Total de puntos

**11 puntos**

---

## HU03 - Consultar el listado de artistas

**Puntos:** 3  
**Responsable:** Felipe

### Descripción
Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan.

### Tareas
- [ ] Analizar endpoint de artistas
- [ ] Definir modelo de datos
- [ ] Implementar consumo API y repositorio
- [ ] Construir pantalla de listado de artistas
- [ ] Manejar estados de carga, vacío y error
- [ ] Implementar navegación al detalle de artista
- [ ] Crear pruebas unitarias
- [ ] Crear pruebas de interfaz
- [ ] Documentar la funcionalidad en wiki
- [ ] Crear Pull Request

---

## HU04 - Consultar la información detallada de un artista

**Puntos:** 3  
**Responsable:** Felipe

### Descripción
Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.

### Tareas
- [ ] Analizar endpoint de detalle de artista
- [ ] Implementar navegación desde listado
- [ ] Construir pantalla de detalle del artista
- [ ] Mostrar atributos relevantes del artista
- [ ] Manejar estados de carga y error
- [ ] Crear pruebas unitarias
- [ ] Crear pruebas de interfaz
- [ ] Documentar la funcionalidad en wiki
- [ ] Crear Pull Request

---

## HU05 - Consultar listado de coleccionistas

**Puntos:** 5  
**Responsable:** Diego

### Descripción
Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese.

### Tareas
- [ ] Analizar endpoint de coleccionistas
- [ ] Definir modelo de datos
- [ ] Implementar consumo API y repositorio
- [ ] Construir pantalla de listado de coleccionistas
- [ ] Manejar estados de carga, vacío y error
- [ ] Implementar navegación al detalle de coleccionista
- [ ] Crear pruebas unitarias
- [ ] Crear pruebas de interfaz
- [ ] Documentar la funcionalidad en wiki
- [ ] Crear Pull Request
---
## Arquitectura
Consultar [aquí](https://github.com/gcucaita/app_movil_vinilos/wiki/Sprint-2-Arquitectura)
---
## Estrategia de pruebas

Consultar [aquí](https://github.com/gcucaita/app_movil_vinilos/wiki/Sprint-2-Estrategia-de-Pruebas)
---
## Resultado esperado del sprint

Al finalizar el sprint, la aplicación deberá permitir:

- consultar el listado de artistas
- visualizar el detalle de un artista
- consultar el listado de coleccionistas
- navegar entre vistas de consulta de forma consistente
- ampliar la cobertura funcional de la app con nuevas entidades del dominio
---
## Evidencias de reuniones semanales

### Semana 5 (27 de abril-3 de mayo)

[Acta semana 5](https://uniandes-my.sharepoint.com/:b:/g/personal/af_gonzalezs1_uniandes_edu_co/IQAiBBORjZw-Q5q2coKBk8xzATEQ38qRBjVbI2Vlke6J-EA?e=UWoObx)

### Semana 6 (4-10 de mayo)

[Acta semana 6](https://uniandes-my.sharepoint.com/:b:/g/personal/af_gonzalezs1_uniandes_edu_co/IQB063By4bRGS6m44MAmNRGlAbwHpFakvy5QF6fDCTWWV6Y?e=tlPUHo)

---
## Aplicar micro-optimizaciones

### 1. Compatibilidad de colores en `MainActivity`

Se reemplazaron llamadas a `getColor(...)` por `ContextCompat.getColor(...)` para evitar errores de compatibilidad con `minSdk 21`.

Archivo modificado:

- `app/src/main/java/com/example/vinilosapp/MainActivity.kt`

Impacto:

- elimina errores `NewApi`
- mejora compatibilidad con versiones antiguas de Android

### 2. Uso correcto de `tint` en layouts AppCompat

Se reemplazo `android:tint` por `app:tint` en vistas `ImageView` dentro de layouts compatibles con AppCompat.

Archivos modificados:

- `app/src/main/res/layout/activity_main.xml`
- `app/src/main/res/layout/activity_musician_list.xml`
- `app/src/main/res/layout/activity_collector_list.xml`
- `app/src/main/res/layout/item_collector.xml`
- `app/src/main/res/layout/item_musician.xml`
- `app/src/main/res/layout/view_header.xml`

Impacto:

- elimina errores `UseAppTint`
- mejora consistencia visual en distintos niveles de API

### 3. Limpieza menor de codigo

Se renombro un parametro lambda no utilizado a `_` para eliminar una advertencia innecesaria y hacer el codigo mas claro.

Archivo modificado:

- `app/src/main/java/com/example/vinilosapp/ui/collectors/CollectorsListActivity.kt`

Impacto:

- reduce ruido de compilacion
- mejora legibilidad

## Resultado de validacion

Se ejecuto nuevamente:

- `./gradlew.bat lintDebug`

Resultado:

- `BUILD SUCCESSFUL`

## Resumen

Se aplicaron micro-optimizaciones enfocadas en compatibilidad Android y limpieza de codigo, corrigiendo los 10 errores que estaban bloqueando Lint. No se hicieron cambios de arquitectura ni refactors grandes; solo ajustes pequenos, seguros y de bajo riesgo.

---
### Retrospectiva

[Starfish Retrospective]