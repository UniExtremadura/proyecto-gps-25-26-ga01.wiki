`std::cout >> "hola"`# Planificación Práctica 1
## Definición de la empresa de desarrollo software
Bandcamp es una tienda de música en línea y una comunidad musical en línea donde fans apasionados descubren artistas que adoran, se conectan con ellos y los apoyan directamente, además de una plataforma de lanzamiento y de promoción para artistas independientes. Abrió su web en septiembre de 2008, y en 2012 posee un catálogo de más de 5 millones de canciones, más de 600.000 álbumes procedentes de 183 países. El 2 de marzo de 2022, Bandcamp fue adquirida por Epic Games.

## Identificación del modelo del proceso de desarrollo a seguir.
El proceso de desarrollo que se va a seguir es el modelo SCRUM.
Scrum es un enfoque ágil para desarrollar productos y servicios innovadores, es un marco de trabajo sencillo, centrado en las personas y basado en valores como honestidad, apertura, valentía, respeto, enfoque, confianza, empoderamiento y colaboración.

Está basado en un desarrollo en planes, el cuál funciona bien si se aplica a problemas bien definidos, predecibles y con pocas probabilidades de sufrir cambios significativos. Este planteamiento es perfecto para el producto a desarrollar. 


## Definición del proceso de desarrollo.
### Roles
Para tener una buena gestión del trabajo, se repartirán los 4 roles entre los miembros del equipo:
>   * Product Owner: Adrián Tercero Pérez
>   * Tech Lead: Eduardo Gómez Almendral
>   * DevOps/QA: Manahen García Garrido
>   * Scrum Master: Rubén Tie Corbacho Pérez

### Reuniones
> * Daily Standup: Diario excepto domingos y festivos a las 22:30 pm, con una duración límite de diez minutos.
> * Sprint Planning: Se desarrollará los domingos a las 10:30 am, con una duración límite de 10 minutos.
> * Sprint Review: Se desarrollará los domingos a las 10:00 am, con una duración límite de 10 minutos.
> * Sprint Retrospective: Se desarrollará los domingos a las 10:10 am, con una duración límite de 10 minutos.
> * Refinement: Se desarrollará los domingos a las 10:20 am, con una duración límite de 10 minutos.

### Calidad Técnica 
**Definition of Ready (DoR)** 
> * Historia con formato "Como [usuario], quiero [funcionalidad], para [beneficio]" 
> * Criterios de aceptación claros (Given/When/Then) 
> * Estimación completada por el equipo 
> * Dependencias técnicas identificadas
> * Mockups disponibles si aplica 

**Definition of Done (DoD)** 
> * Código implementado siguiendo coding standards 
> * Code review aprobado por tech lead 
> * Unit tests ≥80% coverage en código nuevo 
> * CI/CD pipeline verde (build, tests, security scan) 
> * Manual testing completado con criterios de aceptación 
> * Demo aceptada por PO 

### Proceso de Revisión de Código 
> * Quién: Mínimo 1 tech lead + 1 reviewer adicional 
> * Cuándo: <24h días laborables, <4h hotfixes 
> * Criterios: Funcionalidad, legibilidad, performance, security, testing 
> * Proceso: PR → Review → Max 3 iteraciones → Approval → Merge 
> * Estándares de Testing 
> * Cobertura Mínima:
> * Unit Tests: ≥80% código nuevo
> * Integration Tests: endpoints principales 
> * E2E Tests: user journeys críticos
> * Quality Gates: 
> * Build falla si coverage <80%
> * Vulnerabilidades críticas bloquean release

### Herramientas
> * Gestión de proyecto: Flutter
> * Comunicación: Discord
> * Documentación: LaTex
> * Código:GitHub
> * CI/CD: Docker

### Visibilidad y Seguimiento
Métricas a seguir:
> * Burndown chart: Seguimiento del progreso frente a la planificación.
> * Cycle time: Tiempo que tarda una tarea desde que se empieza hasta que se entrega.
> * Defect density: Nº de errores detectados por entrega.
> * Frecuencia de reporting:
> * Reporte semanal en la reunión de Sprint Review (domingos a las 10:00 am).
> * Reporte rápido de incidencias en el daily standup.

### Dashboard:
> * Ubicación: Tablero de GitHub Projects (sincronizado con Issues).
> * Responsable: Tech Lead (Eduardo Gómez Almendral), con apoyo del Scrum Master para mantenerlo actualizado.

### Recursos de Apoyo
> * Documentación del proyecto: La documentación se desarrollará usando google documents
> * Contactos de escalación: Los profesores referentes a ASEE (para el desarrollo del proyecto) y GPS (para la documentación y gestión)

### Entregables
> * Incrementos de producto: Según los requisitos que se establezcan y la evolución del proyecto, se irán incorporando nuevas funcionalidades hasta el máximo establecido por los profesores.
> * Documentación: Se debe realizar la documentación de cada práctica propuesta por los profesores, también se tendrá que documentar todo lo hablado y definido en las reuniones.
> * Reportes: En caso de problemas encontrados, se deberán comunicar por el grupo de WhatsApp adjuntando una explicación del error o problema encontrado, ya sea propio o de otro compañero, y si fuera preciso se tendrá que enviar una foto o vídeo.

## Definición de la idea o producto a desarrollar.
Se realizará una aplicación móvil que permita el consumo musical por parte de los usuarios. Los usuarios objetivos serán aquellas personas con un gusto por la música y permitirá, entre otras funcionalidades, escuchar música, descargarla y compartirla mediante enlaces. 

## Definición de los requisitos.


## Relaciones entre requisitos.


## Tener en cuenta la granularidad de los requisitos.


## Cálculo del esfuerzo del equipo.


## Priorización de los requisitos. 


## Estimación de los requisitos.


## Estimación del proyecto.


## Definición de la planificación, adaptada al proceso de desarrollo a seguir.


## Cálculo del coste del proyecto.
