# Planificación Práctica 1
## Definición de la empresa de desarrollo software
Bandcamp es una tienda de música en línea y una comunidad musical en línea donde fans apasionados descubren artistas que adoran, se conectan con ellos y los apoyan directamente, además de una plataforma de lanzamiento y de promoción para artistas independientes. Abrió su web en septiembre de 2008, y en 2012 posee un catálogo de más de 5 millones de canciones, más de 600.000 álbumes procedentes de 183 países. El 2 de marzo de 2022, Bandcamp fue adquirida por Epic Games.

## Identificación del modelo del proceso de desarrollo a seguir.
El proceso de desarrollo que se va a seguir es el modelo SCRUM.
Scrum es un enfoque ágil para desarrollar productos y servicios innovadores, es un marco de trabajo sencillo, centrado en las personas y basado en valores como honestidad, apertura, valentía, respeto, enfoque, confianza, empoderamiento y colaboración.

Está basado en un desarrollo en planes, el cuál funciona bien si se aplica a problemas bien definidos, predecibles y con pocas probabilidades de sufrir cambios significativos. Este planteamiento es perfecto para el producto a desarrollar. 


## Definición del proceso de desarrollo.
### Roles
Para tener una buena gestión del trabajo, se repartirán los 4 roles entre los miembros del equipo:
>   * **Product Owner**: Adrián Tercero Pérez
>   * **Tech Lead**: Eduardo Gómez Almendral
>   * **DevOps/QA**: Manahen García Garrido
>   * **Scrum Master**: Rubén Tie Corbacho Pérez

### Reuniones
> * **Daily Standup**: Diario excepto domingos y festivos a las 22:30 pm, con una duración límite de diez minutos.
> * **Sprint Planning**: Se desarrollará los domingos a las 10:30 am, con una duración límite de 10 minutos.
> * **Sprint Review**: Se desarrollará los domingos a las 10:00 am, con una duración límite de 10 minutos.
> * **Sprint Retrospective**: Se desarrollará los domingos a las 10:10 am, con una duración límite de 10 minutos.
> * **Refinement**: Se desarrollará los domingos a las 10:20 am, con una duración límite de 10 minutos.

### Calidad Técnica 
**Definition of Ready (DoR)** 
> * Historia con formato "Como [usuario], quiero [funcionalidad], para [beneficio]" 
> * Criterios de aceptación claros(Given/When/Then) 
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
> * **Quién**: Mínimo 1 tech lead + 1 reviewer adicional 
> * **Cuándo**: <24h días laborables, <4h hotfixes 
> * **Criterios**: Funcionalidad, legibilidad, performance, security, testing 
> * **Proceso**: PR → Review → Max 3 iteraciones → Approval → Merge 
> * Estándares de Testing 

**Cobertura Mínima**

> * **Unit Tests**: ≥80% código nuevo
> * **Integration Tests**: endpoints principales 
> * **E2E Tests**: user journeys críticos

**Quality gates**

> * Build falla si coverage <80%
> * Vulnerabilidades críticas bloquean release

### Herramientas
> * **Gestión de proyecto**: Flutter
> * **Comunicación**: Discord
> * **Documentación**: LaTex
> * **Código**:GitHub
> * **CI/CD**: Docker

### Visibilidad y Seguimiento
Métricas a seguir:
> * **Burndown chart**: Seguimiento del progreso frente a la planificación.
> * **Cycle time**: Tiempo que tarda una tarea desde que se empieza hasta que se entrega.
> * **Defect density**: Nº de errores detectados por entrega.

**Frecuencia de reporting**

> * Reporte semanal en la reunión de Sprint Review (domingos a las 10:00 am).
> * Reporte rápido de incidencias en el daily standup.

### Dashboard:
> * **Ubicación**: Tablero de GitHub Projects (sincronizado con Issues).
> * **Responsable**: Tech Lead (Eduardo Gómez Almendral), con apoyo del Scrum Master para mantenerlo actualizado.

### Recursos de Apoyo
> * **Documentación del proyecto**: La documentación se desarrollará usando google documents
> * **Contactos de escalación**: Los profesores referentes a ASEE (para el desarrollo del proyecto) y GPS (para la documentación y gestión)

### Entregables
> * **Incrementos de producto**: Según los requisitos que se establezcan y la evolución del proyecto, se irán incorporando nuevas funcionalidades hasta el máximo establecido por los profesores.
> * **Documentación**: Se debe realizar la documentación de cada práctica propuesta por los profesores, también se tendrá que documentar todo lo hablado y definido en las reuniones.
> * **Reportes**: En caso de problemas encontrados, se deberán comunicar por el grupo de WhatsApp adjuntando una explicación del error o problema encontrado, ya sea propio o de otro compañero, y si fuera preciso se tendrá que enviar una foto o vídeo.

## Definición de la idea o producto a desarrollar.
Se realizará una aplicación móvil que permita el consumo musical por parte de los usuarios. Los usuarios objetivos serán aquellas personas con un gusto por la música y permitirá, entre otras funcionalidades, escuchar música, descargarla y compartirla mediante enlaces. 

## Definición de los requisitos.

### Requisitos funcionales

**Reproducción y descubrimiento de música**

> * **Transmisión de música**: creación de listas de reproducción, reproducción simple, pausa, avance/retroceso.
> * **Motor de búsqueda de contenido**: encontrar música, álbumes o artistas.
> * **Consultar canciones y álbumes**: búsqueda mediante barra o perfiles de artistas.
> * **Filtros por género, fecha y precio**: refinamiento de resultados en el motor de búsqueda.
> * **Recomendaciones**: sugerencias basadas en biblioteca, me gustas y hábitos de escucha.
> * **Trending y contenido destacado**: mostrar canciones/álbumes populares según reproducciones y ventas.


**Interacción de usuarios**

> * **Características de la interacción social**: comentar, dar me gusta.
> * **Valoraciones**: puntuación numérica, título, descripción, fecha, autor.
> * **Notificaciones push**: informar sobre lanzamientos, descuentos o contenido exclusivo.
> * **Gestión de perfiles de usuarios**: edición de datos personales, listas de reproducción, artistas seguidos, foto de perfil; en artistas: nombre artístico, banner, cuenta bancaria.

**Gestión de artistas y contenido**
> * **Gestión de canciones y álbumes**: crear, modificar, borrar.
> * **Control de archivos multimedia**: imágenes de perfil, portadas, subida de audio.
> * **Administración de géneros musicales**: alta de nuevos géneros por administradores.
> * **Gestionar colaboraciones entre artistas**: TODO

**Compras y monetización**

> * **Compra de canciones y álbumes**: mediante pasarelas de pago.
> * **Integración de mercancías**: venta de productos físicos (CDs, vinilos, camisetas).

**Gestión de compras**

> * Órdenes de compra (fecha, estado, pago, tracking).
> * Detalles de pedido (cantidad, formato, precio).
> * Direcciones de envío.
> * Estados de pago (confirmación).

**Analítica**

> * **Análisis para artistas**: estadísticas de escucha, ventas, interacciones (likes, comentarios).
> * **Estadísticas de artista**: copias vendidas, lanzamientos, formatos más vendidos, distribución de ventas.
> * **Métricas de usuario**: patrones de escucha, géneros favoritos, frecuencia de compra.
> * **Datos agregados**: tendencias generales, rankings de popularidad.

### Requisitos no funcionales

> * **Rendimiento**: el sistema debe permitir la transmisión de música sin interrupciones.
> * **Escalabilidad**: soportar un alto número de usuarios concurrentes y catálogos grandes.
> * **Seguridad**: cifrado de datos personales y financieros, cumplimiento con normas (ej. PCI-DSS para pagos).
> * **Usabilidad**: interfaz intuitiva y fácil de usar en diferentes dispositivos.
> * **Accesibilidad**: cumplir estándares de accesibilidad web (ej. WCAG).
> * **Disponibilidad**: sistema online 24/7 con mínima caída.
> * **Compatibilidad**: acceso desde web, móvil (iOS/Android).
> * **Mantenibilidad**: arquitectura modular que permita agregar nuevas funciones sin afectar a las existentes.
> * **Privacidad**: protección de datos de usuarios según normativas (ej. GDPR/LOPD).

## Relaciones entre requisitos.
### Flujo de Publicación de Contenido
**Proceso**
> * El artista envía metadata de la canción/álbum junto con archivos multimedia
> * El componente de autenticación valida la identidad y permisos del artista
> * El componente de gestión de contenidos procesa y almacena la información
> * Se actualiza el índice de búsqueda para incluir el nuevo contenido
> * El sistema de estadísticas registra el nuevo lanzamiento
> * Se notifica a los seguidores del artista sobre el nuevo contenido

**Datos intercambiados**
> * Metadata musical (título, descripción, géneros, colaboradores)
> * Archivos binarios (audio, imágenes)
> * Información de precios por formato
> * Identificadores de usuario y sesión
### Flujo de Compra
**Proceso**
> * El usuario selecciona productos y formatos en el frontend
> * El carrito se sincroniza con el componente de comercio electrónico
> * Se inicia el proceso de pago con validación de datos
> * Una vez confirmado el pago, se crea la orden en el sistema
> * Se actualiza la biblioteca del usuario con los productos adquiridos
> * Se genera confirmación y se prepara el envío (si aplica)

**Datos intercambiados**
> * Información de productos y precios
> * Datos de pago y facturación
> * Direcciones de envío
> * Estados de orden y seguimiento
> * Confirmaciones de transacción
### Flujo de Descubrimiento
**Proceso**
> * El usuario realiza una búsqueda o solicita recomendaciones
> * El motor de búsqueda consulta los índices y aplica filtros
> * El sistema de recomendaciones analiza el historial del usuario
> * Se combinan resultados de búsqueda con sugerencias personalizadas
> * Se ordenan los resultados por relevancia y popularidad
> * Se presenta el contenido al usuario con metadata enriquecida

**Datos intercambiados**
> * Términos de búsqueda y filtros aplicados
> * Historial de comportamiento del usuario
> * Métricas de popularidad y tendencias
> * Resultados ordenados y paginados
> * Metadata de productos y artistas
### Flujo de Valoraciones
**Proceso**
> * El usuario envía una valoración para un producto específico
> * Se valida que el usuario haya adquirido el producto en el formato correspondiente
> * La valoración se almacena y se asocia al producto
> * Se actualiza la puntuación promedio del producto
> * Las estadísticas del artista se actualizan con la nueva valoración
> * La valoración influye en el sistema de recomendaciones

**Datos intercambiados**
> * Puntuaciones numéricas y comentarios textuales
> * Identificadores de usuario y producto
> * Formato específico valorado
> * Historial de compras para validación
> * Métricas actualizadas de productos


## Tener en cuenta la granularidad de los requisitos.
Es fundamental definir los requisitos con un nivel de detalle adecuado que permita su correcta comprensión, implementación y verificación. Cada requisito debe ser claro, medible y alcanzable, evitando tanto formulaciones demasiado generales que dificulten su validación, como descripciones excesivamente técnicas que limiten la flexibilidad del desarrollo.

La granularidad debe ser coherente entre los distintos tipos de requisitos —funcionales, no funcionales y de proceso—, de modo que todos puedan descomponerse fácilmente en historias de usuario o tareas dentro del marco de trabajo Scrum. Esto garantiza una mejor trazabilidad, facilita la planificación y estimación de esfuerzo, y mejora la calidad global del producto.

Asimismo, se recomienda revisar periódicamente la redacción de los requisitos durante las reuniones de Refinement para asegurar que el nivel de granularidad se mantiene consistente con la evolución del proyecto.

## Cálculo del esfuerzo del equipo.


## Priorización de los requisitos. 


## Estimación de los requisitos.


## Estimación del proyecto.


## Definición de la planificación, adaptada al proceso de desarrollo a seguir.


## Cálculo del coste del proyecto.
