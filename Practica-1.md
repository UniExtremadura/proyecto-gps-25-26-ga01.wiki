# Audira - Aplicación Móvil tipo Bandcamp

## Tabla de Contenidos
1. [Definición de la Empresa](#1-definición-de-la-empresa-de-desarrollo-software)
2. [Definición de la Idea o Producto](#2-definición-de-la-idea-o-producto-a-desarrollar)
3. [Definición del Equipo](#3-definición-de-equipo)
4. [Modelo del Proceso de Desarrollo](#4-identificación-del-modelo-del-proceso-de-desarrollo)
5. [Proceso de Desarrollo](#5-definición-del-proceso-de-desarrollo)
6. [Requisitos](#6-requisitos)
7. [Granularidad de Requisitos](#7-granularidad-de-requisitos)
8. [Relaciones entre Requisitos](#8-relaciones-entre-requisitos)
9. [Capacidad del Equipo](#9-cálculo-de-la-capacidad-del-equipo)
10. [Priorización de Requisitos](#10-priorización-de-requisitos)
11. [Estimación del Proyecto](#11-estimación-del-proyecto)
12. [Definición de la Planificación](#12-definición-de-la-planificación)
13. [Cálculo del Coste del Proyecto](#13-cálculo-del-coste-del-proyecto)
---

## 1. Definición de la Empresa de Desarrollo Software

**Bandcamp** es una tienda de música en línea y una comunidad musical en línea donde fans apasionados descubren artistas que adoran, se conectan con ellos y los apoyan directamente, además de una plataforma de lanzamiento y de promoción para artistas independientes.

- **Lanzamiento**: Septiembre 2008
- **Catálogo (2012)**: Más de 5 millones de canciones, más de 600.000 álbumes de 183 países
- **Adquisición**: 2 de marzo de 2022 por Epic Games

---

## 2. Definición de la Idea o Producto a Desarrollar

### Contexto del Proyecto

**Nombre**: Audira

**Descripción**: Aplicación móvil multiplataforma (iOS y Android) que replica las funcionalidades principales de Bandcamp, permitiendo a artistas independientes publicar, gestionar y vender su música directamente a los usuarios, mientras los consumidores pueden descubrir, comprar y gestionar su biblioteca musical.

### Objetivos Estratégicos

#### Para Artistas
- Proporcionar una plataforma para subir y gestionar su contenido musical
- Ofrecer herramientas de análisis sobre el rendimiento de su música
- Facilitar la venta directa de canciones, álbumes y merchandising

#### Para Usuarios/Consumidores
- Descubrir música nueva mediante recomendaciones personalizadas
- Comprar y descargar música de forma segura
- Organizar su biblioteca y listas de reproducción

#### Para la Plataforma
- Crear una experiencia de usuario fluida y moderna
- Garantizar escalabilidad mediante arquitectura de microservicios
- Establecer un sistema de monetización viable

### Idea de Negocio

- **Modelo de ingresos**: Comisión sobre ventas (15% para la plataforma, 85% para el artista)
- **Público objetivo**: 
  - Artistas independientes que buscan control total sobre su música
  - Consumidores interesados en música independiente y alternativa
- **Propuesta de valor**: Conexión directa artista-consumidor sin intermediarios

### Resultado Final Deseado

- Aplicación móvil nativa funcional (iOS y Android)
- Desarrollada con Flutter para multiplataforma
- Sistema de pagos integrado
- Dashboard de analíticas para artistas
- Motor de recomendaciones básico

---

## 3. Definición de Equipo

Para tener una buena gestión del trabajo, se repartirán los 4 roles entre los miembros del equipo:

| Rol | Miembro | Responsabilidades |
|-----|---------|-------------------|
| **Product Owner** | Adrián Tercero Pérez | Definir los objetivos del proyecto, priorizar tareas y representar las necesidades del cliente |
| **Tech Lead** | Eduardo Gómez Almendral | Decisiones técnicas y guiar al equipo en el desarrollo del producto |
| **DevOps/QA** | Manahen García Garrido | Integración continua, despliegues y control de calidad del software |
| **Scrum Master** | Rubén Tie Corbacho Pérez | Facilitar la metodología Scrum, eliminar obstáculos y asegurar comunicación |

---

## 4. Identificación del Modelo del Proceso de Desarrollo

### Modelo Seleccionado: **SCRUM**

#### Justificación
- **Requisitos cambiantes**: El proyecto tiene requisitos que pueden evolucionar durante el desarrollo
- **Entrega incremental**: Se pueden entregar funcionalidades por sprints
- **Equipo pequeño**: 4 personas con roles definidos
- **Duración limitada**: 1 mes requiere iteraciones cortas y feedback continuo
- **Complejidad técnica**: Arquitectura de microservicios que se beneficia de desarrollo iterativo

#### Características del modelo adoptado
- Sprints de 1 semana
- Daily Stand-ups (20:00-22:00h)
- Sprint Planning al inicio de cada sprint
- Sprint Review al final de cada sprint
- Sprint Retrospective para mejora continua
- Refinamiento del Product Backlog continuo

---

## 5. Definición del Proceso de Desarrollo

### Ceremonias y Artefactos

#### Sprint Planning (2h máximo)
- **Cuándo**: Primer día de cada sprint
- **Participantes**: Todo el equipo
- **Objetivo**: Definir el Sprint Goal y seleccionar ítems del Product Backlog
- **Salida**: Sprint Backlog con tareas estimadas

#### Daily Stand-up (15 minutos)
- **Cuándo**: Cada día dentro del horario acordado (20:00h)
- **Formato**: Tres preguntas:
  - ¿Qué hice ayer?
  - ¿Qué haré hoy?
  - ¿Tengo algún impedimento?
- **Nota**: Si no hay trabajo diario, avisar 30 min antes

#### Sprint Review (20 minutos máximo)
- **Cuándo**: Último día del sprint
- **Participantes**: Todo el equipo
- **Objetivo**: Demostrar el incremento funcional
- **Salida**: Feedback para el Product Backlog

#### Sprint Retrospective (20 minutos máximo)
- **Cuándo**: Después de la Review
- **Objetivo**: Identificar mejoras en el proceso
- **Formato**: Start-Stop-Continue
- **Salida**: Acciones de mejora con responsable y fecha

#### Backlog Refinement
- **Frecuencia**: Continua durante el sprint
- **Objetivo**: Preparar historias para próximos sprints (mínimo 2 sprints adelante)

### Flujo de Trabajo

#### Work In Progress (WIP)
- **Límite**: 3 items simultáneos por equipo
- **Razón**: Fomentar la finalización antes de iniciar nuevas tareas

#### Timeboxing
- **Tareas**: Máximo 3 daily stand-ups (3 días)
- **Reuniones**: 20 minutos máximo
- **Bloqueos**: Máximo 48h antes de escalar

### Definition of Ready (DoR)

Una historia está lista para el sprint cuando:
- Tiene criterios de aceptación claros
- El equipo técnico entiende qué construir
- Tiene estimación de esfuerzo
- No tiene dependencias bloqueantes

### Definition of Done (DoD)

Una tarea está completada cuando:
- Código implementado y revisado (PR aprobado)
- Pruebas unitarias pasando
- Documentación técnica actualizada (ADRs si aplica)
- Desplegado en entorno de preproducción
- Aceptado por el Product Owner

### Supuestos Técnicos

#### Stack Tecnológico
- **Frontend**: Flutter (Dart) para desarrollo multiplataforma (iOS + Android)
- **Backend**: Node.js, Python o similar (API RESTful)
- **Arquitectura**: Microservicios
- **Base de datos**: Relacional para datos estructurados
- **Almacenamiento**: Externo para archivos multimedia (audio/imágenes)
- **Pagos**: Integración con pasarelas móviles (Apple Pay, Google Pay)
- **CI/CD**: Codemagic, GitHub Actions o similar
- **Gestión de estado**: Provider, Riverpod o Bloc

### Restricciones Técnicas

- **Tiempo**: 1 mes de desarrollo
- **Equipo**: 4 personas con roles definidos
- **Horario**: 20:00-22:00h (2h diarias), fin de semana (horario flexible, máx. 5h)
- **Formatos de audio**: .mp3, .wav, .flac, .midi
- **Plataformas**: iOS 13+ y Android 9+
- **Infraestructura**: Sin servidor propio (AWS, Firebase, etc.)

### Supuestos de Negocio

- El proyecto es académico, no comercial (por ahora)
- No se implementará sistema de pagos real (solo simulación)
- No se requiere cumplimiento legal completo (GDPR simplificado)
- El merchandising físico será representativo, sin logística real

---

## 6. Requisitos

### 6.1 Requisitos Funcionales por Rol

#### RF-INV: Requisitos para Invitados

##### RF-INV-01: Visualizar contenido limitado
> **Necesidad**: Los invitados necesitan probar la plataforma antes de registrarse

> **Historia de usuario**: Como invitado, quiero poder ver canciones y álbumes destacados en la pantalla de inicio para conocer el contenido disponible

> **Criterios de aceptación**:
> - Mostrar top 10 canciones trending
> - Mostrar últimos lanzamientos
> - Mostrar listado de géneros
> - Navegación fluida entre pantallas

##### RF-INV-02: Reproducción limitada
> **Necesidad**: Permitir preview sin dar acceso completo

> **Historia de usuario**: Como invitado, quiero poder reproducir 10 segundos de una canción para decidir si me interesa

> **Criterios de aceptación**:
> - Reproducción limitada a 10 segundos
> - Mensaje indicando limitación
> - Opción de registro visible
> - Reproductor nativo integrado

##### RF-INV-03: Registro de usuario
> **Necesidad**: Convertir invitados en miembros

> **Historia de usuario**: Como invitado, quiero registrarme en la plataforma para acceder a funcionalidades completas

> **Criterios de aceptación**:
> - Formulario con: email, contraseña, nombre, fecha nacimiento
> - Validación de email único
> - Opción de registro como Miembro o Artista
> - Confirmación de registro por email (simulado)

##### RF-INV-04: Inicio de sesión
> **Necesidad**: Acceder a cuenta existente

> **Historia de usuario**: Como invitado con cuenta, quiero iniciar sesión para acceder a mi perfil

> **Criterios de aceptación**:
> - Formulario con email y contraseña
> - Validación de credenciales
> - Redirección según rol (Miembro/Artista/Admin)
> - Mensaje de error si credenciales incorrectas

---

#### RF-MIE: Requisitos para Miembros

##### RF-MIE-01: Reproducción completa
> **Necesidad**: Acceder a música comprada

> **Historia de usuario**: Como miembro, quiero reproducir canciones completas que he comprado para disfrutar de la música

> **Criterios de aceptación**:
> - Reproducción completa sin límites
> - Controles: play, pause, siguiente, anterior
> - Barra de progreso funcional
> - Control de volumen
> - Reproducción en background (música sigue cuando app en segundo plano)

##### RF-MIE-02: Gestión de biblioteca
> **Necesidad**: Organizar música comprada

> **Historia de usuario**: Como miembro, quiero ver mi biblioteca personal para acceder rápidamente a mi música comprada

> **Criterios de aceptación**:
> - Vista de canciones compradas
> - Vista de álbumes comprados
> - Filtros por: género, artista, fecha de compra
> - Ordenación por: título, artista, fecha

##### RF-MIE-03: Crear listas de reproducción
> **Necesidad**: Organizar música según preferencias

> **Historia de usuario**: Como miembro, quiero crear listas de reproducción personalizadas para organizar mi música por mood o ocasión

> **Criterios de aceptación**:
> - Crear lista con nombre
> - Añadir/eliminar canciones de la lista
> - Editar nombre de lista
> - Eliminar lista
> - Ver todas mis listas

##### RF-MIE-04: Valorar contenido
> **Necesidad**: Expresar opinión sobre música

> **Historia de usuario**: Como miembro, quiero valorar canciones y álbumes que he comprado para ayudar a otros usuarios

> **Criterios de aceptación**:
> - Puntuación de 1-5 estrellas
> - Comentario opcional (max 500 caracteres)
> - Solo si ha comprado el contenido
> - Editar/eliminar propia valoración

##### RF-MIE-05: Búsqueda avanzada
> **Necesidad**: Encontrar contenido específico

> **Historia de usuario**: Como miembro, quiero buscar contenido con filtros avanzados para encontrar exactamente lo que busco

> **Criterios de aceptación**:
> - Filtros: género, precio, fecha lanzamiento
> - Ordenación: popularidad, precio, fecha
> - Resultados ilimitados con paginación

##### RF-MIE-06: Comprar contenido
> **Necesidad**: Adquirir licencias de música

> **Historia de usuario**: Como miembro, quiero comprar canciones o álbumes para poder escucharlos y descargarlos

> **Criterios de aceptación**:
> - Añadir al carrito
> - Ver carrito con resumen
> - Proceso de pago (simulado)
> - Confirmación de compra
> - Contenido disponible inmediatamente en biblioteca

##### RF-MIE-07: Descargar contenido
> **Necesidad**: Descargar música comprada

> **Historia de usuario**: Como miembro, quiero descargar canciones y álbumes comprados

> **Criterios de aceptación**:
> - Botón de descarga visible solo en contenido comprado
> - Descarga en formato original
> - Registro de descargas realizadas

##### RF-MIE-08: Gestionar perfil
> **Necesidad**: Actualizar información personal

> **Historia de usuario**: Como miembro, quiero editar mi perfil para mantener mi información actualizada

> **Criterios de aceptación**:
> - Editar: nombre, apellidos, username, email, fecha nacimiento
> - Cambiar foto de perfil
> - Cambiar contraseña
> - Ver historial de compras
> - Lista de artistas seguidos

##### RF-MIE-09: Recibir recomendaciones
> **Necesidad**: Descubrir nueva música

> **Historia de usuario**: Como miembro, quiero recibir recomendaciones personalizadas basadas en mis gustos para descubrir nueva música

> **Criterios de aceptación**:
> - Analizar biblioteca y valoraciones del usuario
> - Sugerir canciones/álbumes similares
> - Sugerir nuevos artistas relacionados
> - Actualizar recomendaciones semanalmente

##### RF-MIE-10: Seguir artistas
> **Necesidad**: Añadir artistas favoritos

> **Historia de usuario**: Como miembro, quiero seguir a mis artistas favoritos

> **Criterios de aceptación**:
> - Botón "Seguir" en perfil de artista
> - Ver lista de artistas seguidos en mi perfil
> - Dejar de seguir

---

#### RF-ART: Requisitos para Artistas

##### RF-ART-01: Gestión de perfil artístico
> **Necesidad**: Presentarse profesionalmente

> **Historia de usuario**: Como artista, quiero gestionar mi perfil artístico para presentar mi identidad musical al público

> **Criterios de aceptación**:
> - Editar: nombre artístico, username artístico, biografía
> - Subir foto de perfil y banner
> - Añadir enlaces a redes sociales
> - Ver número de seguidores
> - Configurar cuenta bancaria (simulado)

##### RF-ART-02: Subir canciones
> **Necesidad**: Publicar contenido musical

> **Historia de usuario**: Como artista, quiero subir canciones a la plataforma para venderlas a usuarios

> **Criterios de aceptación**:
> - Formulario: título, descripción, género(s), fecha lanzamiento, precio
> - Seleccionar archivo audio desde almacenamiento del dispositivo (.mp3, .wav, .flac, .midi)
> - Subir portada (imagen) desde galería o cámara
> - Especificar álbum al que pertenece (opcional)
> - Añadir colaboradores
> - Vista previa antes de publicar
> - Barra de progreso durante subida

##### RF-ART-03: Subir álbumes
> **Necesidad**: Agrupar canciones

> **Historia de usuario**: Como artista, quiero crear álbumes para agrupar mis canciones y venderlas como colección

> **Criterios de aceptación**:
> - Formulario: título, descripción, género(s), año, precio total
> - Seleccionar canciones existentes o subir nuevas
> - Subir portada del álbum
> - Definir orden de canciones
> - Añadir colaboradores al álbum

##### RF-ART-04: Gestionar contenido publicado
> **Necesidad**: Mantener catálogo actualizado

> **Historia de usuario**: Como artista, quiero editar o eliminar mis canciones y álbumes para mantener mi catálogo actualizado

> **Criterios de aceptación**:
> - Ver lista de todo mi contenido
> - Editar metadata de canciones/álbumes
> - Cambiar precio
> - Ocultar/mostrar contenido
> - Eliminar contenido (solo si no tiene ventas)
> - Historial de modificaciones

##### RF-ART-05: Ver estadísticas
> **Necesidad**: Analizar rendimiento

> **Historia de usuario**: Como artista, quiero ver estadísticas de mi música para entender qué contenido funciona mejor

> **Criterios de aceptación**:
> - Dashboard con:
>   - Número de reproducciones por canción
>   - Ventas totales y por ítem
>   - Valoraciones promedio
>   - Comentarios recientes
>   - Evolución temporal (gráficos)
>   - Número de seguidores nuevos
> - Filtros por: canción, álbum, rango de fechas
> - Exportar datos a CSV

##### RF-ART-06: Gestionar colaboraciones
> **Necesidad**: Trabajar con otros artistas

> **Historia de usuario**: Como artista, quiero añadir colaboradores a mis canciones y álbumes para dar crédito y compartir ganancias

> **Criterios de aceptación**:
> - Añadir artistas colaboradores por username
> - Especificar rol: feat., productor, compositor
> - Definir porcentaje de ganancias
> - Los colaboradores deben aceptar
> - Ver historial de colaboraciones

##### RF-ART-07: Acceso a Studio
> **Necesidad**: Centralizar gestión artística

> **Historia de usuario**: Como artista, quiero acceder a una vista Studio específica para gestionar todo mi contenido desde un solo lugar

> **Criterios de aceptación**:
> - Menú de navegación con enlace "Studio"
> - Dashboard con resumen de:
>   - Contenido publicado
>   - Estadísticas recientes
>   - Notificaciones relevantes
> - Acceso rápido a: subir contenido, ver estadísticas, gestionar perfil

---

#### RF-ADM: Requisitos para Administradores

##### RF-ADM-01: Gestionar géneros musicales
> **Necesidad**: Mantener catálogo de géneros actualizado

> **Historia de usuario**: Como administrador, quiero agregar, editar o eliminar géneros musicales para mantener la clasificación de contenido organizada

> **Criterios de aceptación**:
> - Crear nuevo género con nombre único
> - Editar nombre de género existente
> - Eliminar género (solo si no tiene contenido asociado)
> - Ver lista completa de géneros

##### RF-ADM-02: Moderar contenido
> **Necesidad**: Controlar calidad y legalidad del contenido

> **Historia de usuario**: Como administrador, quiero revisar y moderar contenido subido para asegurar calidad y cumplimiento de políticas

> **Criterios de aceptación**:
> - Ver contenido pendiente de aprobación
> - Aprobar/rechazar canciones y álbumes
> - Ocultar contenido inapropiado
> - Eliminar contenido que viole políticas
> - Notificar a artista sobre moderación

##### RF-ADM-03: Gestionar usuarios
> **Necesidad**: Administrar cuentas de usuarios

> **Historia de usuario**: Como administrador, quiero gestionar cuentas de usuarios para resolver problemas y aplicar políticas

> **Criterios de aceptación**:
> - Ver lista de todos los usuarios
> - Filtrar por: rol, fecha registro, estado
> - Suspender/activar cuentas
> - Ver actividad reciente de usuario
> - Eliminar cuenta de usuario (si no cumple normas éticas)

##### RF-ADM-04: Ver métricas globales
> **Necesidad**: Analizar rendimiento de la plataforma

> **Historia de usuario**: Como administrador, quiero ver métricas globales de la plataforma para tomar decisiones estratégicas

> **Criterios de aceptación**:
> - Dashboard con:
>   - Usuarios registrados (total y nuevos)
>   - Contenido publicado (canciones/álbumes)
>   - Ventas totales y tendencias
>   - Canciones más populares (trending)
>   - Artistas más exitosos
>   - Géneros más populares
> - Filtros por rango de fechas
> - Gráficos de evolución temporal

##### RF-ADM-05: Gestionar contenido destacado
> **Necesidad**: Curar experiencia de inicio

> **Historia de usuario**: Como administrador, quiero seleccionar contenido destacado para la página de inicio para mejorar la experiencia de usuarios nuevos

> **Criterios de aceptación**:
> - Seleccionar canciones/álbumes para sección destacados
> - Ordenar elementos destacados
> - Establecer fechas de inicio/fin de destacado
> - Vista previa de página de inicio

---

### 6.2 Requisitos Funcionales Transversales

#### RF-TRA-01: Motor de búsqueda
> **Necesidad**: Sistema centralizado de búsqueda

> **Historia de usuario**: Como usuario de cualquier tipo, quiero buscar contenido en la plataforma de forma rápida y precisa

> **Criterios de aceptación**:
> - Búsqueda por: título canción, título álbum, nombre artista, género
> - Resultados categorizados (canciones, álbumes, artistas)
> - Búsqueda con autocompletado
> - Resultados ordenados por relevancia

#### RF-TRA-02: Sistema de notificaciones
> **Necesidad**: Mantener usuarios informados

> **Historia de usuario**: Como usuario, quiero recibir notificaciones sobre eventos relevantes

> **Criterios de aceptación**:
> - Notificaciones push en la aplicación
> - Tipos de notificaciones:
>   - Nuevo lanzamiento de artista seguido
>   - Confirmación de compra

#### RF-TRA-03: Sistema de carrito de compra
> **Necesidad**: Gestionar compras múltiples

> **Historia de usuario**: Como miembro, quiero añadir múltiples productos a un carrito para comprarlos en una sola transacción

> **Criterios de aceptación**:
> - Añadir canciones/álbumes al carrito
> - Ver resumen del carrito
> - Eliminar ítems del carrito
> - Calcular precio total
> - Persistir carrito entre sesiones
> - Proceder al pago

#### RF-TRA-04: Sistema de pagos
> **Necesidad**: Procesar transacciones

> **Historia de usuario**: Como miembro, quiero completar compras de forma segura

> **Criterios de aceptación**:
> - Integración con pasarela de pago (simulada)
> - Métodos: tarjeta de crédito, Stripe (simulados)
> - Confirmación de pago
> - Generación de recibo/factura
> - Historial de pagos en perfil
> - Manejo de errores de pago

#### RF-TRA-05: Gestión de archivos multimedia
> **Necesidad**: Almacenar y servir contenido

> **Historia de usuario**: Como sistema, necesito gestionar archivos de audio e imágenes de forma eficiente

> **Criterios de aceptación**:
> - Subida de archivos de audio: .mp3, .wav, .flac, .midi
> - Subida de imágenes: .jpg, .png, .webp
> - Validación de formato y tamaño
> - Almacenamiento en servicio externo (S3, Cloudinary, etc.)
> - Streaming de audio eficiente
> - Compresión de imágenes automática

---

### 6.3 Requisitos No Funcionales

#### RNF-01: Rendimiento
- Tiempo de carga de pantalla principal: < 2 segundos
- Tiempo de respuesta de búsqueda: < 1 segundo
- Inicio de reproducción de audio: < 1.5 segundos

#### RNF-02: Seguridad
- Contraseñas hasheadas (bcrypt o similar)
- Autenticación mediante JWT o tokens seguros
- Comunicación cifrada (HTTPS/TLS)
- Validación de entrada en todos los formularios
- Permisos de app apropiados (almacenamiento, micrófono si aplica)

#### RNF-03: Usabilidad
- Interfaz nativa adaptada a Material Design (Android) y Cupertino UI (iOS)
- Navegación intuitiva con máximo 3 taps para funciones principales
- Mensajes de error claros y accionables
- Feedback visual (loaders, animaciones) en todas las acciones
- Soporte para modo oscuro/claro

#### RNF-04: Escalabilidad
- Arquitectura de microservicios desacoplados en backend
- Base de datos optimizada con índices apropiados
- Paginación en listas largas
- Lazy loading de imágenes

#### RNF-05: Mantenibilidad
- Código Flutter bien estructurado (Clean Architecture o similar)
- Documentación de widgets y clases principales
- README con instrucciones de build y deployment
- Cobertura de pruebas mínima del 70%

#### RNF-06: Compatibilidad
- **iOS**: 13.0 o superior (iPhone 6s en adelante)
- **Android**: 9.0 (API 28) o superior
- **Orientación**: Soporte vertical (portrait) principalmente

#### RNF-07: Disponibilidad
- Backend uptime objetivo: 95%
- Estrategia de backup diaria del backend
- Plan de recuperación ante desastres

---

## 7. Granularidad de Requisitos

### 7.1 Criterios de División

Una historia debe dividirse si:
- Estimación > 16 horas para un desarrollador
- Involucra más de 2 microservicios
- Tiene dependencias externas complejas
- Requiere investigación técnica

### 7.2 Descomposición de Historias en Tareas

**Ejemplo: RF-ART-02 (Subir canciones)**

Esta historia es demasiado grande para un sprint. Se descompone en:

#### Subtarea 1: Backend - Endpoint de subida
- Crear endpoint POST /api/songs
- Validar formato de archivo
- Almacenar archivo en servicio cloud
- Guardar metadata en base de datos
- **Estimación**: 8 horas

#### Subtarea 2: Frontend - Formulario de subida
- Crear componente de formulario
- Validación de campos
- Preview de portada
- Manejo de progreso de subida
- **Estimación**: 6 horas

#### Subtarea 3: Integración multimedia
- Integrar con servicio de almacenamiento
- Generar URLs firmadas
- Implementar retry en caso de fallo
- **Estimación**: 5 horas

#### Subtarea 4: Testing
- Pruebas unitarias del endpoint
- Pruebas de integración
- Pruebas E2E del flujo completo
- **Estimación**: 4 horas

**Total**: 23 horas → Puede completarse en 1 sprint con 2 desarrolladores

---

## 8. Relaciones entre Requisitos

### 8.1 Matriz de Dependencias

```
RF-INV-04 (Registro) ← BASE
└─→ RF-INV-05 (Login)
    ├─→ RF-MIE-01 a RF-MIE-10 (Todas funciones de Miembro)
    ├─→ RF-ART-01 a RF-ART-07 (Todas funciones de Artista)
    └─→ RF-ADM-01 a RF-ADM-05 (Todas funciones de Admin)

RF-MIE-06 (Comprar) ← CRÍTICO
├─→ RF-MIE-01 (Reproducción completa)
├─→ RF-MIE-02 (Biblioteca)
├─→ RF-MIE-04 (Valoraciones)
├─→ RF-MIE-07 (Descargas)
└─→ RF-TRA-03 (Carrito) → RF-TRA-04 (Pagos)

RF-ART-02 (Subir canciones) ← CRÍTICO
├─→ RF-ART-03 (Álbumes)
├─→ RF-ART-04 (Gestionar contenido)
├─→ RF-ART-05 (Estadísticas)
├─→ RF-TRA-05 (Gestión multimedia)
└─→ RF-INV-01 (Visualización para invitados)

RF-TRA-01 (Búsqueda) ← TRANSVERSAL
└─→ RF-MIE-05 (Búsqueda avanzada)
```

---

## 9. Cálculo de la Capacidad del Equipo

### 9.1 Capacidad Individual

**Horario laboral**: Variable según dedicación individual  
**Días laborables**: Lunes a Viernes = 5 días/semana
**Fin de semana**: Se usará para modificación y terminar requisitos faltantes (se prevé un máx. de 4h por día). 

### Distribución de Tiempo por Miembro

| Miembro | Rol | Horas/día | Otros proyectos | Tiempo personal | Actividades Scrum | Horas-esfuerzo disponibles |
|---------|-----|-----------|-----------------|-----------------|-------------------|---------------------------|
| **Manahen** | DevOps / QA | 5h | 1h | 1h | 1h | **2h** |
| **Adrián** | Product Owner | 5.5h | 1.5h | 1h | 1h | **2h** |
| **Rubén** | Scrum Master | 3h | 0.5h | 0h | 0.5h | **2h** |
| **Eduardo** | Tech Lead | 5h | 1h | 1h | 1h | **2h** |
| **TOTAL/Día** | — | **18.5h** | **4h** | **3h** | **3.5h** | **8h** |

### Capacidad por Sprint (1 semana)

- **Días laborables**: 5 días
- **Horas-esfuerzo totales por sprint**: 8h/día × 5 días = **40 horas**
- **Horas-esfuerzo por desarrollador/sprint**: 10 horas

---

## 10. Priorización de Requisitos

| ID           | Requisito                      | Tipo          | Prioridad (0–10) | Estimación (horas) | Sprint |
|---------------|--------------------------------|----------------|------------------|--------------------|---------|
| RF-INV-03     | Registro de usuario            | Funcional      | 10               | 10                 | 1       |
| RF-INV-04     | Inicio de sesión               | Funcional      | 10               | 4                  | 1       |
| RF-INV-01     | Visualizar contenido limitado  | Funcional      | 9                | 8                  | 1       |
| RF-ADM-01     | Gestionar géneros musicales    | Funcional      | 8                | 6                  | 1       |
| RF-MIE-08     | Gestionar perfil               | Funcional      | 8                | 6                  | 1       |
| RF-TRA-05     | Gestión de archivos multimedia | Funcional      | 8                | 8                  | 1       |
| RF-ART-02     | Subir canciones                | Funcional      | 9                | 6                  | 2       |
| RF-TRA-04     | Sistema de pagos               | Funcional      | 9                | 5                  | 2       |
| RF-ART-01     | Gestión de perfil artístico    | Funcional      | 8                | 5                  | 2       |
| RF-INV-02     | Reproducción limitada          | Funcional      | 8                | 2                  | 2       |
| RF-TRA-03     | Sistema de carrito de compra   | Funcional      | 8                | 4                  | 2       |
| RF-MIE-06     | Comprar contenido              | Funcional      | 7                | 5                  | 2       |
| RF-ART-03     | Subir álbumes                  | Funcional      | 7                | 6                  | 2       |
| RF-MIE-04     | Valorar contenido              | Funcional      | 6                | 3                  | 2       |
| RF-ART-07     | Acceso a Studio                | Funcional      | 6                | 3                  | 2       |
| RF-TRA-01     | Motor de búsqueda              | Funcional      | 6                | 4                  | 2       |
| RF-MIE-01     | Reproducción completa          | Funcional      | 8                | 2                  | 3       |
| RF-MIE-02     | Gestión de biblioteca          | Funcional      | 6                | 6                  | 3       |
| RF-MIE-03     | Crear listas de reproducción   | Funcional      | 6                | 6                  | 3       |
| RF-MIE-10     | Seguir artistas                | Funcional      | 6                | 3                  | 3       |
| RF-MIE-07     | Descargar contenido            | Funcional      | 5                | 6                  | 3       |
| RF-ART-04     | Gestionar contenido publicado  | Funcional      | 5                | 4                  | 3       |
| RF-ART-05     | Ver estadísticas               | Funcional      | 5                | 2                  | 3       |
| RF-MIE-05     | Búsqueda avanzada              | Funcional      | 4                | 2                  | 3       |
| RNF-02        | Seguridad                      | No funcional   | 4                | 3                  | 3       |
| RNF-03        | Usabilidad                     | No funcional   | 4                | 2                  | 3       |
| RNF-01        | Rendimiento                    | No funcional   | 4                | 1                  | 3       |
| RNF-04        | Escalabilidad                  | No funcional   | 4                | 3                  | 3       |
| RNF-05        | Mantenibilidad                 | No funcional   | 4                | 1                  | 3       |
| RNF-06        | Compatibilidad                 | No funcional   | 4                | 2                  | 3       |
| RNF-07        | Disponibilidad                 | No funcional   | 4                | 1                  | 3       |
| RF-ADM-02     | Moderar contenido              | Funcional      | 3                | 2                  | 3       |
| RF-ADM-03     | Gestionar usuarios             | Funcional      | 3                | 2                  | 3       |
| RF-TRA-02     | Sistema de notificaciones      | Funcional      | 3                | 4                  | 3       |
| RF-MIE-09     | Recibir recomendaciones        | Funcional      | 2                | 1                  | 3       |
| RF-ART-06     | Gestionar colaboraciones       | Funcional      | 2                | 1                  | 3       |
| RF-ADM-04     | Ver métricas globales          | Funcional      | 2                | 1                  | 3       |
| RF-ADM-05     | Gestionar contenido destacado  | Funcional      | 2                | 2                  | 3       |

---

## 11. Estimación del Proyecto

### 11.1. Número y duración de los sprints
Se realizarán tres Sprints, cada uno con una duración de 1 semana.  

**Esfuerzo Total:**  
- Desarrollo puro: 160 horas  
- Reuniones y ceremonias: 7 horas  
- Bugs y correcciones: 30 horas  
- **Total:** 197 horas  

### 11.2. 38 Requisitos entre 3 Sprints
- En el 1º Sprint se realizarán un total de 6 Requisitos.  
- En el 2º Sprint se realizarán 10 Requisitos.  
- En el 3º Sprint se realizarán 22 Requisitos.  

### 11.3. Viabilidad Inicial
El proyecto se considerará exitoso si cumple:  

**Métricas Técnicas**  
- Cobertura de pruebas: Mínimo 70% en componentes críticos (unit tests + widget tests)  
- Tiempo de carga: < 5 segundos para pantalla principal  
- Tiempo de build: < 4 minutos en CI/CD  
- Disponibilidad del backend: 90% uptime  
- Bugs críticos: 0 en producción al finalizar el proyecto  

**Métricas Funcionales**  
- Funcionalidades core implementadas: 100% de las historias de usuario críticas  
- Roles de usuario: 4 roles funcionando (Invitado, Miembro, Artista, Administrador)  
- Flujos completos: Mínimo 3 flujos end-to-end operativos:  
  - Registro → Login → Compra → Añadir a biblioteca → Reproducción  
  - Artista → Subir canción → Ver estadísticas  
  - Usuario → Biblioteca → Crear Lista de Reproducción →Seleccionar Canciones → Reproducción  

**Métricas de Proceso**  
- Velocidad del equipo: Estabilizada a partir del Sprint 2  
- Cumplimiento de sprints: 80% de las historias completadas según compromiso  

---

## 12. Definición de la Planificación

### Tabla de Planificación Audira
![Proyecto Audira 1.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Proyecto%20Audira%201.png)
![Proyecto Audira 2.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Proyecto%20Audira%202.png)

### Tabla de Planificación de las Épicas
![Epica1.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Epica1.png)
![Epica2 1.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Epica2%201.png)
![Epica2 2.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Epica2%202.png)
![Epica3.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Epica3.png)
![Epica4.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Epica4.png)
![Epica5.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Epica5.png)

### Tabla de Planificación Completa Sprint 1
![SPR1 Completo 1.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/SPR1%20Completo%201.png)
![SPR1 Completo 2.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/SPR1%20Completo%202.png)

### Diagrama de Grantt
![Audira2.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Audira2.png)
![Audira3.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Audira3.png)
![Audira4.png](https://github.com/UniExtremadura/proyecto-gps-25-26-ga01/blob/Capturas-Wiki/Audira4.png)

---

## 13. Cálculo del Coste del Proyecto

### 13.1 Costes de Personal
Tarifa por hora según rol:  
- Tech Lead: 25 €/h  
- DevOps/QA: 25 €/h  
- Scrum Master: 25 €/h  
- Product Owner: 25 €/h  

*Cálculo:*

| Rol            | Coste/h | Horas estimadas | Total (€) |
|----------------|---------|----------------|-----------|
| Product Owner  | 25 €/h  | 40h            | 1000 €     |
| Tech Lead      | 25 €/h  | 40h            | 1000 €     |
| DevOps/QA      | 25 €/h  | 40h            | 1000 €     |
| Scrum Master   | 25 €/h  | 40h            | 1000 €     |
| **Total estimado** | —     | 160h          | 4,000 €   |

### 13.2 Costes de Infraestructura
Servicios externos (estimados para 3 meses):

| Servicio                 | Proveedor               | Coste Mensual |
|--------------------------|------------------------|---------------|
| Backend API Hosting      | Heroku/Railway          | 0€ (tier gratuito) |
| Base de datos PostgreSQL | Heroku/Supabase         | 0€ (tier gratuito) |
| Almacenamiento           | Firebase Storage / AWS S3 | 10€ |
| Push Notifications       | Firebase Cloud Messaging | 0€ |
| CI/CD para Flutter       | Codemagic (tier gratuito)| 0€ |

**TOTAL INFRAESTRUCTURA:** 10 €

### 13.3 Costes de Herramientas

| Herramienta   | Coste | Notas                  |
|---------------|-------|------------------------|
| GitHub        | 0€    | Plan estudiante/gratuito |
| VS Code       | 0€    | Gratuito               |
| Figma         | 0€    | Plan gratuito          |
| Trello/Jira   | 0€    | Plan gratuito          |
| WhatsApp      | 0€    | Gratuito               |

**TOTAL HERRAMIENTAS:** 0 €

### 13.4 Coste Total del Proyecto

| Concepto       | Importe |
|----------------|---------|
| Personal       | 4,000 € |
| Infraestructura| 10 €    |
| Herramientas   | 0 €     |
| **TOTAL**      | 4,010 € |
