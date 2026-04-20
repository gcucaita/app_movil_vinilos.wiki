# Inception

## Objetivo de la fase

La fase de inception tiene como propósito preparar al equipo para el desarrollo del proyecto, definiendo el backlog de producto, estimando el esfuerzo de las historias de usuario, organizando la distribución del trabajo, acordando las reglas del equipo y configurando el repositorio.

---

## Franja de reunión del equipo

El equipo acordó reunirse de forma periódica los días lunes en la siguiente franja:

**Lunes:** 8:00 p. m. a 9:00 p. m.

Durante esta reunión se revisará:

- Avance de tareas
- Bloqueos
- Estado del sprint
- Pull Requests pendientes
- Ajustes de planeación
- Acuerdos técnicos o funcionales

---

## Reglas de trabajo del equipo

El equipo definió las siguientes reglas de trabajo para asegurar una colaboración efectiva:

1. **Comunicación constante**
   - El equipo mantendrá comunicación activa por WhatsApp
   - Cualquier bloqueo deberá comunicarse oportunamente.

2. **Asistencia a reuniones**
   - Todos los integrantes deben asistir a la reunión semanal de los lunes.
   - Si alguien no puede asistir, debe informar con anticipación.

3. **Asignación clara de responsabilidades**
   - Cada historia tendrá un responsable principal.
   - Sin embargo, el trabajo será colaborativo y podrá recibir apoyo del resto del equipo.

4. **Uso de ramas**
   - Cada funcionalidad se desarrollará en una rama `feature/*`.
   - La integración se realizará mediante Pull Request hacia `develop`.

5. **Revisión por pares**
   - Ningún cambio será integrado sin revisión de al menos otro integrante del equipo.
   - Se revisará código, funcionamiento y cumplimiento de criterios de aceptación.

6. **Pruebas antes de integrar**
   - Antes de crear un Pull Request se deben ejecutar pruebas locales.
   - Solo se integrarán cambios que no afecten la estabilidad del proyecto.

7. **Cumplimiento de tiempos**
   - Cada integrante debe comprometerse con las tareas asignadas dentro del sprint.
   - Si existe riesgo de retraso, debe comunicarse lo antes posible.

8. **Respeto y colaboración**
   - Se espera comunicación respetuosa, disposición para ayudar y compromiso con los objetivos del equipo.

9. **Uso de GitHub**
   - Issues, milestones, labels y Pull Requests serán el medio oficial para el seguimiento del trabajo.

---

## Criterio de estimación

La estimación de las historias de usuario se realizó usando puntos de historia con escala Fibonacci:

- **3 puntos:** baja complejidad
- **5 puntos:** complejidad media
- **8 puntos:** alta complejidad o incertidumbre

Se consideraron los siguientes factores:

- Complejidad funcional
- Navegación entre pantallas
- Integración con API
- Validaciones
- Manejo de errores
- Pruebas requeridas

---

## Backlog de producto

| ID | Historia de usuario | Descripción | Puntos | Sprint |
|---|---|---|---:|---|
| HU01 | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan | 5 | Sprint 1 |
| HU02 | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él | 3 | Sprint 1 |
| HU03 | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan | 3 | Sprint 2 |
| HU04 | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él | 3 | Sprint 2 |
| HU05 | Consultar listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese | 5 | Sprint 2 |
| HU06 | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales | 3 | Sprint 3 |
| HU07 | Crear un álbum | Como coleccionista quiero agregar un álbum al listado | 5 | Sprint 3 |
| HU08 | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | 5 | Sprint 3 |

---

## Resumen de puntos por sprint

| Sprint | Historias | Total puntos |
|---|---|---:|
| Sprint 1 | HU01, HU02 | 8 |
| Sprint 2 | HU03, HU04, HU05 | 11 |
| Sprint 3 | HU06, HU07, HU08 | 13 |

---

## Priorización del backlog

La priorización se definió con base en los siguientes criterios:

1. **Primero las historias de consulta**, porque permiten construir la base funcional del sistema.
2. **Reducción del riesgo técnico**, validando primero la integración con la API.
3. **Incrementalidad**, entregando valor funcional en cada sprint.
4. **Dependencias funcionales**, dejando para el final las historias de creación y asociación.

---

## Asignación general del equipo

| Integrante | Historias asignadas |
|---|---|
| Danna | HU01, HU02 |
| Felipe | HU03, HU04 |
| Diego | HU05, HU06 |
| Gonzalo | HU07, HU08 |

---

## Configuración inicial del repositorio

Durante la fase de inception se dejará configurado el repositorio con:

- milestone `Sprint 1`
- milestone `Sprint 2`
- milestone `Sprint 3`

---

## Prototipo 

[Prototipo](https://www.figma.com/design/g04fSQohrbxdgHL7kBm3em/Sin-t%C3%ADtulo?node-id=0-1&t=7jAyFy46xRfDhpht-1)
> [!NOTE]
> Para una navegación sin contratiempos es importante ir a las opciones y seleccionar la opción ocultar la UI: 
<img width="275" height="323" alt="image" src="https://github.com/user-attachments/assets/6fe3f0bc-9910-430a-902d-4909db641439" />


---
## Evidencias de reuniones semanales

### Semana 1 (23-29 de marzo)

[Bitácora semana 1](https://github.com/gcucaita/app_movil_vinilos/blob/main/docs/ACTA%20DE%20REUNIÓN%20-%201%20Inception.pdf)

### Semana 2 (6-12 de abril)

[Bitácora semana 2](https://github.com/gcucaita/app_movil_vinilos/blob/main/docs/ACTA%20DE%20REUNIÓN%20-%202%20Inception.pdf)
---
## Retrospectiva

Enlace a [Retrospectiva](https://miro.com/app/board/uXjVHfgYcj0=/) Starfish.