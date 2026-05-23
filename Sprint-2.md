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
# Análisis de Desempeño

## Resumen General

La aplicación presenta un comportamiento estable en términos de consumo de CPU y memoria durante los escenarios principales de uso, incluyendo arranque, transición entre background y foreground, reposo e interacción con pantallas de listado y detalle.

## Hallazgos Principales

- El mayor consumo de recursos ocurre durante el arranque inicial, lo cual es esperado por la carga de vistas, recursos y primeras consultas al backend.
- En reposo, la aplicación mantiene un uso bajo de CPU y un consumo de memoria estable.
- Al pasar de background a foreground, la restauración de la interfaz es rápida y no presenta picos importantes de CPU.
- No se evidencian bloqueos prolongados de interfaz en los flujos analizados.
- La memoria tiende a estabilizarse después de la interacción, lo que sugiere una liberación adecuada de recursos.

## Mejoras Aplicadas

- Se reforzó el uso de corrutinas para ejecutar operaciones de red y acceso a datos fuera del hilo principal.
- Se redujo el impacto de cachés en memoria, manteniendo solo las instantáneas necesarias.
- Se ajustó la liberación de recursos visuales en pantallas de detalle para evitar retención innecesaria de memoria.

## Impacto Esperado

- Mejor respuesta de la interfaz bajo operaciones de carga.
- Menor presión de memoria durante la navegación entre pantallas.
- Comportamiento mas consistente en dispositivos de gama media y alta.

## Conclusión

En general, la aplicación muestra un desempeño adecuado y estable. Las optimizaciones aplicadas mejoran la capacidad de respuesta y reducen el impacto en memoria sin alterar el comportamiento funcional principal.


---
### Retrospectiva

[Starfish Retrospective](https://miro.com/app/board/uXjVHTUu4Bs=/?share_link_id=10286848669)

<h2>Velocidad y planificación</h2>
<p>El Sprint 2 incrementó la carga de trabajo a 11 puntos de historia de usuario, distribuidos de forma asimétrica: 5 puntos en la primera semana y 6 en la segunda. Este reparto reconoce que el equipo tiene mayor capacidad hacia el cierre del sprint, lo que es un avance en la planificación respecto al Sprint 1.</p>

![BurndownChart_sprint2](https://github.com/gcucaita/app_movil_vinilos/blob/assets/docs/velocidad_2.png)

<h2>Semana 1</h2>
<p>Se completaron 4 de los 5 puntos planificados, generando una deuda de 1 punto (20% de incumplimiento). La brecha con la línea ideal es notablemente menor que en el Sprint 1, donde el desvío fue del 50%. Esto indica una mejora en la estimación y en el ritmo de trabajo temprano.</p>

<h2>Semana 2</h2>
<p>El equipo entregó 7 puntos en la segunda semana (6 planificados + 1 de deuda), logrando el 100% del sprint. A diferencia del Sprint 1, donde la recuperación exigió duplicar la velocidad, aquí bastó con un incremento de un solo punto sobre la meta semanal, lo que refleja un ritmo más sostenible.</p>

Semana | Puntos esperados | Puntos entregados | Diferencia
-- | -- | -- | --
Semana 1 | 5 | 4 | −1 pt
Semana 2 | 6 | 7 | +1 pt
Total | 11 | 11 | 0 pts

<h2>Comparativa entre sprints</h2>

Sprint| Puntos totales| Deuda semana 1 | % deuda | % Sprint completado
-- | -- | -- | -- | --
Sprint 1 | 8 | 2 pts | 50% | 100%
Sprint 2 | 11 | 1 pt | 20% | 100%

<h2>Conclusiones y acciones para el próximo sprint</h2>
<p>El equipo demuestra una mejora sostenida en precisión de estimación y capacidad de entrega. Para el Sprint 3 se recomienda mantener la distribución asimétrica si el equipo naturalmente acelera en la segunda semana, revisar qué bloqueó el punto pendiente en semana 1 para evitar patrones repetitivos, y evaluar si es viable comprometer 12 o más puntos, dado el crecimiento de la velocidad observada.</p>