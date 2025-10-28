# Informe de la práctica — Gestión del Proyecto en JIRA

## Tabla de Contenidos
1. [Introducción](#1-Introducción)
2. [Proceso seguido](#2-Proceso-seguido)
3. [Análisis de la asignación (según informes de JIRA)](#3-Análisis-de-la-asignación-(-según-informes-de-JIRA-))
4. [Diagrama de Flujo Acumulado](#4-Diagrama-de-Flujo-Acumulado)
5. [Conclusiones](#5-Conclusiones)
---
## 1. Introducción  
El objetivo de esta práctica ha sido trasladar la planificación inicial del proyecto, definida en *ProjectLibre*, a la herramienta *JIRA*. En ella se han gestionado las *épicas*, *historias de usuario (HU)* y *subtareas*, manteniendo la correspondencia con el modelo de planificación temporal y de trabajo definido previamente.  

El propósito final era conseguir una asignación coherente y equilibrada de las horas de trabajo entre los miembros del equipo, así como documentar el proceso de gestión y seguimiento del proyecto en un entorno ágil.

---

## 2. Proceso seguido  

El proceso de migración desde el archivo de *ProjectLibre* a *JIRA* se llevó a cabo siguiendo un protocolo común para asegurar la coherencia entre ambos entornos y la correcta trazabilidad de las tareas.

### *Creación de épicas:*  
Se definieron cinco épicas principales, correspondientes a los distintos roles o áreas funcionales del proyecto (*Funcionalidades Transversales, Artista, Administrador, Miembro e Invitado*).
En las épicas no se ha asignado un responsable individual, ya que todo el grupo participa de forma conjunta en su desarrollo.  
Por este motivo, se ha completado únicamente el campo *Equipo*, que representa al grupo como responsable global de cada épica.

### *Importación de Historias de Usuario (HU):*  
- Cada HU se trasladó manualmente desde el modelo *Proyecto Audira* en ProjectLibre.  
- Se definieron los campos de Descripción, Subtareas, Actividades vinculadas, Fechas de Inicio y Fin, Responsable, Equipo asociado y los Story Point (las horas de trabajo estimadas para completar la tarea al completo).  
- Las HU se distribuyeron entre los tres sprints del proyecto siguiendo la planificación original.

### *Definición de subtareas:*  
- Las subtareas se extrajeron directamente del modelo *Modelo Épica* de ProjectLibre.  
- Cada subtarea representa una acción específica necesaria para completar su HU.  
- Se asignaron las fechas de inicio y vencimiento, su descripción, responsables y los Story points, manteniendo la coherencia con las HU correspondientes.

### *Asignación de personas:*  
- En las HU donde participan dos o más personas, no se ha asignado un responsable concreto; como en las épicas, solo se ha completado el campo *Equipo* para reflejar la responsabilidad compartida del grupo.
- En las HU desarrolladas por dos personas, en la asignación de las subtareas se repartieron equilibradamente según las horas estimadas, garantizando una carga de trabajo similar.  
- En las HU individuales, las subtareas se asignaron directamente al responsable principal.  

### *Campos definidos en JIRA:*  

* **Descripción (HU)**: Extraída de la wiki del requisito correspondiente.
* **Descripción (Subtarea)**: Redacción breve de la acción a realizar.
* **Actividades vinculadas**: Basado en el campo de Sucesores (Blocks) y Predecesores (is blocked by) según los modelos del ProjectLibre, solo se rellenará en las HU.
* **Persona asignada**: Según el reparto acordado o la responsabilidad única.
* **Fecha de inicio**: Tomada del modelo *Proyecto Audira*, la fecha de inicio de las Subtareas será la misma que la asignada en la HU a la que pertenece.
* **Fecha de vencimiento**: Fecha final de la HU según ProjectLibre, respecto a las Subtareas será la misma que la asignada en la HU.
* **Team**: Equipo asociado en el modelo original.
* **Story Points / Esfuerzo**: Basado en el campo de trabajo (horas necesarias para completar la tarea) del ProjectLibre.

---
## 3. Análisis de la asignación (según informes de JIRA)

Tras la creación y planificación del proyecto en *JIRA*, se generaron los informes de carga de trabajo y distribución de esfuerzo.  
El análisis de dichos informes permitió comprobar lo siguiente:

* Las horas totales de cada HU coinciden con la suma de las horas de sus subtareas, manteniendo la coherencia con ProjectLibre.  
* La distribución de las tareas entre los miembros del equipo es equilibrada y coherente con los tiempos definidos.  
* Los tres sprints presentan una carga de trabajo en horas uniforme (aunque la cantidad de tareas entre los sprints sea muy diferente la suma del trabajo de cada sprint es similar), lo que favorece la estabilidad y continuidad del desarrollo.  
* Las fechas de inicio y fin mantienen la planificación temporal establecida en el modelo original.  

---
## 4. Diagrama de Flujo Acumulado
![DiagramaFlujoAcumulado.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/DiagramaFlujoAcumulado.png)

---
## 5. Conclusiones  

* Se ha logrado trasladar con éxito toda la planificación y estructura de ProjectLibre a JIRA, manteniendo la consistencia de las HU y subtareas.  
* El protocolo definido ha garantizado una correcta trazabilidad de la información y un reparto equitativo del esfuerzo entre los participantes.  
* Los informes de JIRA confirman una asignación de tareas coherente, equilibrada y alineada con los objetivos de cada sprint.  
* La práctica ha demostrado la utilidad de combinar herramientas de planificación tradicional (*ProjectLibre*) con plataformas ágiles (*JIRA*) para obtener una visión completa y controlada del avance del proyecto.
