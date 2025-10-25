# Informe de la práctica — Gestión del Proyecto en JIRA

## Tabla de Contenidos
1. [Introducción](#1-Introducción)
2. [...](#.-.-.)
---
## 1. Introducción  
El objetivo de esta práctica ha sido trasladar la planificación inicial del proyecto, definida en *ProjectLibre*, a la herramienta *JIRA*.  
En ella se han gestionado las *épicas*, *historias de usuario (HU)* y *subtareas*, manteniendo la correspondencia con el modelo de planificación temporal y de trabajo definido previamente.  

El propósito final era conseguir una asignación coherente y equilibrada de las horas de trabajo entre los miembros del equipo, así como documentar el proceso de gestión y seguimiento del proyecto en un entorno ágil.

---

## 2. Proceso seguido  

El proceso de migración desde el archivo de *ProjectLibre* a *JIRA* se llevó a cabo siguiendo un protocolo común para asegurar la coherencia entre ambos entornos y la correcta trazabilidad de las tareas.

### *Creación de épicas:*  
Se definieron cinco épicas principales, correspondientes a los distintos roles o áreas funcionales del proyecto (*Funcionalidades Transversales, Artista, Administrador, Miembro e Invitado*).

### *Importación de Historias de Usuario (HU):*  
- Cada HU se trasladó manualmente desde el modelo *Proyecto Audira* en ProjectLibre.  
- Se incluyeron los campos de descripción, fechas de inicio y fin, responsable y equipo asociado.  
- Las HU se distribuyeron entre los tres sprints del proyecto siguiendo la planificación original.

### *Definición de subtareas:*  
- Las subtareas se extrajeron directamente del modelo *Modelo Épica* de ProjectLibre.  
- Cada subtarea representa una acción específica necesaria para completar su HU.  
- Se asignaron fechas y responsables manteniendo la coherencia con las HU correspondientes.

### *Asignación de personas:*  
- En las HU desarrolladas por dos personas, las subtareas se repartieron equilibradamente según las horas estimadas, garantizando una carga de trabajo similar.  
- En las HU individuales, las subtareas se asignaron directamente al responsable principal.  

### *Campos definidos en JIRA:*  

|| *Campo* || *Fuente / Criterio* ||
| *Descripción (HU)* | Extraída de la wiki del requisito correspondiente. |
| *Descripción (Subtarea)* | Redacción breve de la acción a realizar. |
| *Persona asignada* | Según el reparto acordado o la responsabilidad única. |
| *Fecha de inicio* | Tomada del modelo *Proyecto Audira*. |
| *Fecha de vencimiento* | Fecha final de la HU según ProjectLibre. |
| *Team* | Equipo asociado en el modelo original. |
| *Story Points / Esfuerzo* | Basado en el campo de trabajo del ProjectLibre. |

---
## 3. Análisis de la asignación (según informes de JIRA)

Tras la creación y planificación del proyecto en *JIRA*, se generaron los informes de carga de trabajo y distribución de esfuerzo.  
El análisis de dichos informes permitió comprobar lo siguiente:

* Las horas totales de cada HU coinciden con la suma de las horas de sus subtareas, manteniendo la coherencia con ProjectLibre.  
* La distribución de las tareas entre los miembros del equipo es equilibrada y coherente con los tiempos definidos.  
* Los tres sprints presentan una carga de trabajo uniforme, lo que favorece la estabilidad y continuidad del desarrollo.  
* Las fechas de inicio y fin mantienen la planificación temporal establecida en el modelo original.  

---
## 4. Conclusiones  

* Se ha logrado trasladar con éxito toda la planificación y estructura de ProjectLibre a JIRA, manteniendo la consistencia de las HU y subtareas.  
* El protocolo definido ha garantizado una correcta trazabilidad de la información y un reparto equitativo del esfuerzo entre los participantes.  
* Los informes de JIRA confirman una asignación de tareas coherente, equilibrada y alineada con los objetivos de cada sprint.  
* La práctica ha demostrado la utilidad de combinar herramientas de planificación tradicional (*ProjectLibre*) con plataformas ágiles (*JIRA*) para obtener una visión completa y controlada del avance del proyecto.
