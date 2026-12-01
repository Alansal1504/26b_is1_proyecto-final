
# Módulo 8: Asignación de Aulas

> **Equipo 5**  
> **Integrantes:** Jorge Uriel Vidal Morales, Melany Joana Toledo Escamilla, Alan Daniel Salas Gutierrez y Samuel Riveroll Vargas.

## Resumen

El **Módulo de Asignación de Aulas** es fundamental para el control, administración y optimización de los espacios físicos y virtuales de la institución educativa. Su objetivo principal es gestionar la infraestructura escolar (aulas y auditorios), registrar su capacidad y recursos disponibles, y coordinar la asignación de espacios para clases regulares, exámenes y eventos especiales, garantizando que no existan sobrecupos ni empalmes de horarios.

## Objetivo y Alcance

### Objetivo

Gestionar la infraestructura escolar (aulas y auditorios) y coordinar la asignación de espacios para clases regulares, exámenes y eventos especiales, garantizando la disponibilidad de espacios y evitando cruces de horarios para la comunidad estudiantil y docente.

### Alcance

Control, administración y optimización de los espacios físicos y virtuales de la institución educativa, registrando su capacidad y recursos disponibles para clases, exámenes y eventos.

## Requerimientos funcionales

**RF-01. Registro y administración de espacios**

El sistema deberá permitir al Administrador / Coordinador registrar, modificar y dar de baja aulas, auditorios y otros espacios institucionales, especificando su identificador, edificio, tipo de espacio, capacidad máxima y estado de disponibilidad.

**RF-02. Administración de recursos e instalaciones**

El sistema deberá permitir al Administrador / Coordinador registrar y actualizar los recursos disponibles en cada espacio, como proyectores, computadoras, mobiliario y otros equipos necesarios para las actividades académicas.

**RF-03. Detección de conflictos de horarios**

El sistema deberá verificar que un aula o espacio no se encuentre asignado a más de una clase, examen o evento durante un mismo intervalo de tiempo. En caso de detectar un traslape, deberá impedir la asignación e informar el conflicto.

**RF-04. Validación de aforo y capacidad**

El sistema deberá comprobar que la cantidad de personas previstas para una clase, examen o evento no exceda la capacidad máxima registrada para el espacio solicitado. Si se supera el aforo permitido, deberá rechazar la asignación e informar el motivo.

**RF-05. Consulta de aulas y recursos disponibles**

El sistema deberá permitir a los usuarios autorizados consultar el catálogo de aulas y espacios institucionales, mostrando su ubicación, capacidad, tipo de espacio, estado y recursos disponibles.

**RF-06. Consulta de horarios y asignaciones de espacios**

El sistema deberá permitir consultar los horarios de ocupación de aulas y auditorios, identificando los espacios disponibles y ocupados durante las fechas y horarios seleccionados.

**RF-07. Solicitud de espacios académicos**

El sistema deberá permitir al Profesor y al Administrador / Coordinador registrar solicitudes de espacios para clases, exámenes o eventos, indicando el tipo de actividad, fecha, horario, cantidad estimada de asistentes y recursos requeridos.

**RF-08. Asignación y confirmación de espacios**

El sistema deberá permitir al Administrador / Coordinador asignar un aula o espacio institucional a una actividad académica. Antes de confirmar la asignación, deberá verificar la disponibilidad, evitar traslapes y comprobar el cumplimiento de la capacidad máxima permitida.

**RF-09. Modificación y cancelación de asignaciones**

El sistema deberá permitir al Administrador / Coordinador modificar o cancelar asignaciones de espacios existentes. Las modificaciones deberán someterse nuevamente a las validaciones de disponibilidad y aforo. Cuando una asignación sea cancelada, el espacio deberá quedar disponible para nuevas reservas en el horario correspondiente.

## Actores

| Actor | Descripción |
|---|---|
| Administrador / Coordinador | Personal de la institución educativa con autoridad administrativa y académica sobre la gestión de infraestructura y organización de espacios escolares. |
| Profesor | Personal docente de la institución educativa que participa en actividades académicas y hace uso de los espacios destinados a la enseñanza y evaluación. |
| Alumno | Estudiante inscrito en la institución educativa que utiliza los espacios escolares para asistir a clases, evaluaciones y otras actividades académicas. |

## Diagrama de casos de uso

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor Alumno
actor Profesor
actor "Administrador / Coordinador" as Admin

rectangle "MÓDULO DE ASIGNACIÓN DE AULAS" {
  usecase "Consultar aulas y recursos\ndisponibles" as UC1
  usecase "Consultar horarios y\nasignaciones de espacios" as UC2
  usecase "Solicitar espacio para clases,\nexámenes o eventos" as UC3
  usecase "Registrar infraestructura\n(aulas y auditorios)" as UC4
  usecase "Gestionar capacidad y\nrecursos disponibles" as UC5
  usecase "Asignar y coordinar\nespacios" as UC6
  usecase "Validar disponibilidad\n(sin sobrecupos ni empalmes)" as UC7
  usecase "Modificar o cancelar\nasignación de espacio" as UC8

  UC6 ..> UC7 : <<include>>
}

Alumno --> UC1
Alumno --> UC2
Profesor --> UC1
Profesor --> UC2
Profesor --> UC3
Admin --> UC1
Admin --> UC2
Admin --> UC3
Admin --> UC4
Admin --> UC5
Admin --> UC6
Admin --> UC8
@enduml
```

![Diagrama de casos de uso del Módulo 8: Aulas](resources/imgs/m8_Aulas_casos_uso.png)

### Descripción de los casos de uso

- **UC1: Consultar aulas y recursos disponibles:** Permite a alumnos, profesores y administradores filtrar y visualizar el catálogo de aulas activas junto con su equipamiento instalado.
- **UC2: Consultar horarios y asignaciones de espacios:** Muestra la cuadrícula de ocupación por día y hora para verificar qué espacios están reservados o libres.
- **UC3: Solicitar espacio para clases, exámenes o eventos:** Permite a docentes y coordinadores enviar una solicitud indicando fecha, horario, aforo y tipo de actividad.
- **UC4: Registrar infraestructura (aulas y auditorios):** Utilizado por la administración para dar de alta, modificar datos o retirar recintos del inventario escolar.
- **UC5: Gestionar capacidad y recursos disponibles:** Actualiza el aforo máximo permitido e inventario de instalaciones (tecnología y mobiliario) asociadas a un aula.
- **UC6: Asignar y coordinar espacios:** Vincula un grupo o evento a un aula específica en un bloque de tiempo determinado.
- **UC7: Validar disponibilidad (sin sobrecupos ni empalmes) `<<include>>`:** Proceso automatizado que verifica en tiempo real que el aula esté libre y que los inscritos no superen la capacidad máxima.
- **UC8: Modificar o cancelar asignación de espacio:** Permite ajustar los parámetros de una reserva existente o liberar el aula para dejarla disponible nuevamente.

## Diagrama de estados

Los dos diagramas siguientes describen objetos diferentes dentro del Módulo 8. Los estados específicos constituyen una propuesta de modelado que debe validarse con las reglas del equipo.

### Estados de la solicitud de espacio

```plantuml
@startuml e5_m8_aulas_estados_solicitud
title Estados de la Solicitud de Espacio

skinparam shadowing false
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam state {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

[*] --> Registrada : Registrar solicitud (RF-07 / UC3)

state Registrada {
    Registrada : **entry /** Guardar tipo de actividad, fecha, horario, aforo y recursos
}

Registrada --> EnValidacion : Iniciar verificación automática (UC7)

state EnValidacion as "En Validación" {
    EnValidacion : **do /** Verificar conflictos de horario (RF-03)
    EnValidacion : **do /** Comprobar aforo y capacidad máxima (RF-04)
}

EnValidacion --> Rechazada : [Conflicto de horario O sobrecupo]
EnValidacion --> Aprobada : [Espacio libre Y aforo válido (< 5s)]

state Rechazada {
    Rechazada : **entry /** Informar motivo de rechazo al solicitante
}
Rechazada --> [*]

state Aprobada {
    Aprobada : **entry /** Autorizar solicitud y disparar generación de asignación (RF-08 / UC6)
}
Aprobada --> [*]

note right of EnValidacion
  La verificación debe completarse
  en menos de 5 segundos (RNF-01).
end note

@enduml
```

Representa el ciclo de vida de una solicitud iniciada por un profesor o por el Administrador / Coordinador. Se verifica la disponibilidad del espacio y el aforo antes de aprobarla o rechazarla. Una solicitud aprobada puede generar una asignación de aula.

**Código fuente:** [e5_m8_aulas_estados_solicitud.uml](../docs/architecture/diagrams/e5_m8_aulas_estados_solicitud.uml)

![Diagrama de estados de una solicitud de espacio del Módulo 8](../docs/architecture/diagrams/e5_m8_aulas_estados_solicitud.png)

### Estados de la asignación de aula

```plantuml
@startuml e5_m8_aulas_estados_asignacion
title Estados de la Asignación de Aula

skinparam shadowing false
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam state {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

[*] --> Programada : Confirmar asignación (RF-08 / UC6)

state Programada {
    Programada : **entry /** Bloquear horario en BD y actualizar caché
}

Programada --> Revalidando : Modificar asignación (RF-09 / UC8)

state Revalidando as "Validando Modificación" {
    Revalidando : **do /** Comprobar disponibilidad y aforo (RF-03, RF-04)
}

Revalidando --> Programada : [Cambios válidos / Guardar modificación]
Revalidando --> Programada : [Conflicto / Mantener asignación original]

Programada --> Cancelada : Cancelar asignación (RF-09 / UC8)
Programada --> EnUso : Alcanzar fecha y hora de inicio

state EnUso as "En Uso" {
    EnUso : **entry /** Ejecutar clase, examen o evento
}

EnUso --> Cancelada : Suspensión extraordinaria / Liberación anticipada
EnUso --> Finalizada : Concluir bloque horario

state Cancelada {
    Cancelada : **entry /** Liberar espacio en BD y caché para nuevas reservas
}
Cancelada --> [*]

state Finalizada {
    Finalizada : **entry /** Registrar historial de uso y liberar espacio
}
Finalizada --> [*]

note right of Revalidando
  Toda modificación se somete
  nuevamente a validación (RF-09).
end note

@enduml
```

Representa una reserva ya aprobada que puede programarse, modificarse, entrar en uso, finalizar o cancelarse. Cuando se modifica la asignación, se comprueban nuevamente la disponibilidad del aula y la capacidad antes de guardar los cambios.

**Código fuente:** [e5_m8_aulas_estados_asignacion.uml](../docs/architecture/diagrams/e5_m8_aulas_estados_asignacion.uml)

![Diagrama de estados de una asignación de aula del Módulo 8](../docs/architecture/diagrams/e5_m8_aulas_estados_asignacion.png)

## Glosario y Abreviaturas

| Abreviatura / Término | Definición |
| :--- | :--- |
| **AUL-TEO** | Aula Teórica: Espacio físico destinado a clases magistrales o teóricas. |
| **AUD-CEN** | Auditorio Central: Espacio de alta capacidad para conferencias o evaluaciones masivas. |
| **CAP-AUL** | Capacidad del Aula: Límite máximo de alumnos permitidos por normativa de espacio/aforo. |

## Requerimientos No funcionales

1. **RNF-01 Tiempo de Respuesta en Validaciones:** Garantizar que la verificación de disponibilidad e idoneidad del aula se realice en menos de 5 segundos durante el proceso de programación de horarios y exámenes.

## Diagramas de Contexto (Nivel 0 y Nivel 1)

```plantuml
@startuml Modulo8_Aulas_Completo
title Módulo 8: Asignación de Aulas (Nivel 0 y Nivel 1)

skinparam defaultTextAlignment center
skinparam packageStyle rectangle
skinparam shadowing false

package "Nivel 0 (Contexto)" {
    rectangle "Módulo de Alumnos" as modAlumnos0
    rectangle "Módulo Calendario de Exámenes" as modExamenes0
    rectangle "Módulo de Inscripciones" as modInscripciones0
    rectangle "Administrador / Coordinador" as admin0

    storage "Sistema de Gestión y\nAsignación de Aulas" as sistema0

    admin0 --> sistema0 : Gestión de infraestructura y asignaciones
    modAlumnos0 --> sistema0 : Consulta aula de horario / Valida aforo para cambio de grupo
    modExamenes0 --> sistema0 : Solicitud de aula para evaluación
    modInscripciones0 --> sistema0 : Solicitud de aula para clase regular

    sistema0 --> modAlumnos0 : Detalle de espacio y confirmación de cupo
    sistema0 --> modExamenes0 : Confirmación / Rechazo de aula libre
    sistema0 --> modInscripciones0 : Confirmación / Rechazo de aula libre
}

package "Nivel 1 (Contenedores / Subsistemas)" {
    rectangle "Administrador / Coordinador" as admin1
    rectangle "Profesor / Alumno" as user1

    rectangle "Módulo de Alumnos" as modAlumnos1
    rectangle "Módulo Calendario de Exámenes" as modExamenes1
    rectangle "Módulo de Inscripciones" as modInscripciones1

    rectangle "Aplicación Web / Móvil\n(Front-End)" as app1

    package "API Backend (Servicios de Aulas)" {
        storage "Servicio de Gestión\nde Infraestructura" as infraSvc1
        storage "Servicio de Asignación\ny Reservas" as reserSvc1
        storage "Servicio de Consulta\nde Espacios" as consultaSvc1
        storage "Validador de Disponibilidad\ny Aforo" as validSvc1
    }

    database "Cache de Horarios" as cache1
    database "Base de Datos de Infraestructura" as db1
    queue "Cola de Eventos" as queue1

    storage "Servicio de Notificaciones" as notifSvc1

    ' Conexiones de Actores e Interfaces
    admin1 --> app1 : HTTP/S
    user1 --> app1 : HTTP/S

    app1 --> infraSvc1 : HTTP/REST
    app1 --> reserSvc1 : HTTP/REST
    app1 --> consultaSvc1 : HTTP/REST

    ' Integración de Módulos Externos hacia el Backend
    modAlumnos1 --> consultaSvc1 : HTTP/REST (Consulta aula / aforo)
    modExamenes1 --> reserSvc1 : HTTP/REST (Reserva examen)
    modInscripciones1 --> reserSvc1 : HTTP/REST (Reserva clase regular)

    ' Lógica interna del Backend y Persistencia
    reserSvc1 --> validSvc1
    infraSvc1 --> db1
    reserSvc1 --> db1
    consultaSvc1 --> cache1
    consultaSvc1 --> db1

    ' Procesamiento Asíncrono
    reserSvc1 --> queue1
    queue1 --> notifSvc1
}
@enduml
```

![Diagramas de contexto (Nivel 0 y Nivel 1) del Módulo 8: Aulas](resources/imgs/m8_Aulas_contexto.png)

### Descripción del diagrama de nivel 0 (Contexto)

- **Administrador / Coordinador:** Interactúa con el sistema registrando la infraestructura física, definiendo aforos y gestionando directamente las asignaciones manuales o correcciones.
- **Módulo de Alumnos:** Envía peticiones de consulta sobre la ubicación física del aula para su horario o verifica la disponibilidad de aforo en caso de solicitudes de cambio de grupo.
- **Módulo Calendario de Exámenes:** Emite solicitudes de reserva de espacios (aulas o auditorios) para la aplicación de evaluaciones parciales, ordinarias, extraordinarias y de título.
- **Módulo de Inscripciones:** Solicita la asignación e idoneidad de espacios físicos para el catálogo de clases regulares del periodo académico.

### Descripción del diagrama de nivel 1 (Contenedores / Subsistemas)

#### Capa de Presentación

- **Front-End:** Interfaz web/móvil para que administradores, docentes y alumnos gestionen y consulten espacios mediante llamadas HTTP/S seguras.

#### Servicios Backend

- **Servicios de Infraestructura (infraSvc1):** Administra el catálogo de recintos, capacidad máxima, edificios e inventarios de equipamiento (tecnología, proyectores).
- **Servicio de Asignación y Reservas (reserSvc1):** Procesa y coordina las solicitudes de espacio recibidas tanto desde el Front-End como desde los módulos externos (Inscripciones y Exámenes).
- **Validador de Disponibilidad y Aforo (validSvc1):** Subcomponente especializado que efectúa en tiempo real las comprobaciones algorítmicas de ocupación de horario y validación de aforo antes de confirmar cualquier reserva.
- **Servicio de Consulta de Espacios (consultaSvc1):** Atiende las búsquedas de horarios y aulas aprovechando la capa de *Caché de Horarios* para asegurar respuestas de alta velocidad.

#### Infraestructura de Soporte

- **Procesamiento Asíncrono y Eventos:** Emplea una *Cola de Eventos* para desacoplar el envío de notificaciones hacia los usuarios u otros subsistemas al confirmarse un cambio o asignación de espacio.

## Diagramas de Componentes por Caso de Uso

### UC01: Consultar aulas y recursos disponibles

```plantuml
@startuml UC01_Componentes_Consultar_Aulas_Recursos
title Diagrama de Componentes - UC01: Consultar aulas y recursos disponibles

skinparam componentStyle uml2
skinparam linetype ortho
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam component {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam package {
    BackgroundColor #F8FAFC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam database {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam interface {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

package "Actores / Clientes" {
    [Navegador Web / App Móvil\n(Alumno, Profesor, Admin)] as FrontEnd
    [Módulo de Alumnos] as ModAlumnos
}

component "Módulo 8: Asignación de Aulas" {
    [Servicio de Consulta de Espacios\n(consultaSvc1)] as ConsultaSvc
    [Servicio de Infraestructura\n(infraSvc1)] as InfraSvc
    
    interface "IInfraestructura" as IInf
    InfraSvc -right- IInf
    ConsultaSvc ..> IInf : <<use>>

    database "Caché de Horarios" as Cache
    database "Base de Datos de\nInfraestructura" as DB
}

interface "API REST Consultas\n(GET /aulas)" as API_Cons
ConsultaSvc -up- API_Cons

FrontEnd ..> API_Cons : HTTP/S (Filtrar catálogo y equipos)
ModAlumnos ..> API_Cons : HTTP/REST (Detalle de aula)

ConsultaSvc --> Cache : Consulta catálogo en caché
ConsultaSvc --> DB : Lee aulas activas y equipamiento
InfraSvc --> DB : Lee inventario de instalaciones

note right of Cache
  Prioriza lectura en caché
  para respuesta rápida.
end note

@enduml
```

![Diagrama de Componentes UC01 del Módulo 8: Aulas](resources/imgs/m8_aulas/Diagrama_componentes_caso1.jpeg)

#### Descripción
- **Actores / Clientes:** La interfaz *Front-End* (para alumnos, profesores y administradores) y el *Módulo de Alumnos* consumen la interfaz `API REST Consultas (GET /aulas)` para filtrar el catálogo de recintos activos y obtener detalles de espacios específicos.
- **Servicios y Flujo Interno:** El *Servicio de Consulta de Espacios (`consultaSvc1`)* atiende las peticiones priorizando la lectura desde la *Caché de Horarios* para garantizar respuestas rápidas; cuando requiere información actualizada o detallada, consulta la *Base de Datos de Infraestructura* y se apoya en el *Servicio de Infraestructura (`infraSvc1`)* mediante la interfaz `IInfraestructura` para obtener el inventario de equipamiento instalado.

---

### UC02: Consultar horarios y asignaciones

```plantuml
@startuml UC02_Componentes_Consultar_Horarios
title Diagrama de Componentes - UC02: Consultar horarios y asignaciones

skinparam componentStyle uml2
skinparam linetype ortho
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam component {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam package {
    BackgroundColor #F8FAFC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam database {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam interface {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

package "Actores / Clientes" {
    [Navegador Web / App Móvil\n(Alumno, Profesor, Admin)] as FrontEnd
    [Módulo de Alumnos] as ModAlumnos
}

component "Módulo 8: Asignación de Aulas" {
    [Servicio de Consulta de Espacios\n(consultaSvc1)] as ConsultaSvc
    [Servicio de Asignación y Reservas\n(reserSvc1)] as ReserSvc
    
    interface "IAsignaciones" as IAsig
    ReserSvc -right- IAsig
    ConsultaSvc ..> IAsig : <<use>>

    database "Caché de Horarios" as Cache
    database "Base de Datos de\nInfraestructura" as DB
}

interface "API REST Consultas\n(GET /horarios)" as API_Cons
ConsultaSvc -up- API_Cons

FrontEnd ..> API_Cons : HTTP/S (Cuadrícula por día y hora)
ModAlumnos ..> API_Cons : HTTP/REST (Ubicación de horario)

ConsultaSvc --> Cache : Lectura rápida de ocupación
ConsultaSvc --> DB : Consulta bloques reservados/libres
ReserSvc --> DB : Lee asignaciones vigentes

note right of ConsultaSvc
  Devuelve la cuadrícula de
  ocupación por día y bloque.
end note

@enduml
```

![Diagrama de Componentes UC02 del Módulo 8: Aulas](resources/imgs/m8_aulas/Diagrama_componentes_caso2.jpeg)

#### Descripción
- **Actores / Clientes:** Los usuarios desde el *Front-End* y el *Módulo de Alumnos* realizan peticiones a `API REST Consultas (GET /horarios)` para visualizar la cuadrícula de ocupación por día y bloque horario o verificar la ubicación física asignada a un grupo.
- **Servicios y Flujo Interno:** El *Servicio de Consulta de Espacios (`consultaSvc1`)* lee la disponibilidad en tiempo real desde la *Caché de Horarios* y la *Base de Datos de Infraestructura*, integrándose a través de la interfaz `IAsignaciones` con el *Servicio de Asignación y Reservas (`reserSvc1`)* para consolidar los bloques reservados y libres vigentes.

---

### UC03: Solicitar espacio para clases, exámenes o eventos

```plantuml
@startuml UC03_Componentes_Solicitar_Espacio
title Diagrama de Componentes - UC03: Solicitar espacio para clases, exámenes o eventos

skinparam componentStyle uml2
skinparam linetype ortho
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam component {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam package {
    BackgroundColor #F8FAFC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam database {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam queue {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam interface {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

package "Actores / Solicitantes" {
    [Navegador Web / App Móvil\n(Profesor / Coordinador)] as FrontEnd
    [Módulo de Inscripciones] as ModInscripciones
    [Módulo Calendario de Exámenes] as ModExamenes
}

component "Módulo 8: Asignación de Aulas" {
    [Servicio de Asignación y Reservas\n(reserSvc1)] as ReserSvc
    
    database "Base de Datos de\nInfraestructura" as DB
    queue "Cola de Eventos" as Queue
    [Servicio de Notificaciones] as NotifSvc
}

interface "API REST Solicitudes\n(POST /solicitudes)" as API_Sol
ReserSvc -up- API_Sol

FrontEnd ..> API_Sol : HTTP/S (Fecha, horario, aforo, actividad)
ModInscripciones ..> API_Sol : HTTP/REST (Solicitud clase regular)
ModExamenes ..> API_Sol : HTTP/REST (Solicitud evaluación)

ReserSvc --> DB : Registra solicitud en estado Registrada
ReserSvc --> Queue : Publica evento de nueva solicitud
Queue --> NotifSvc : Notifica al Coordinador Académico

note right of Queue
  Desacopla el envío de avisos
  al registrar la petición.
end note

@enduml
```

![Diagrama de Componentes UC03 del Módulo 8: Aulas](resources/imgs/m8_aulas/Diagrama_componentes_caso3.jpeg)

#### Descripción
- **Actores / Solicitantes:** Profesores y coordinadores (vía *Front-End*), junto con el *Módulo de Inscripciones* (clases regulares) y el *Módulo Calendario de Exámenes* (evaluaciones), envían peticiones a `API REST Solicitudes (POST /solicitudes)` especificando fecha, bloque horario, aforo y tipo de actividad.
- **Servicios y Persistencia:** El *Servicio de Asignación y Reservas (`reserSvc1`)* almacena la petición en estado *Registrada* dentro de la *Base de Datos de Infraestructura* y publica un evento en la *Cola de Eventos*, permitiendo que el *Servicio de Notificaciones* informe de forma asíncrona al Administrador / Coordinador.

---

### UC04: Registrar infraestructura

```plantuml
@startuml UC04_Componentes_Registrar_Infraestructura
title Diagrama de Componentes - UC04: Registrar infraestructura

skinparam componentStyle uml2
skinparam linetype ortho
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam component {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam package {
    BackgroundColor #F8FAFC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam database {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam interface {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

package "Actores" {
    [Navegador Web / App Móvil\n(Administrador / Coordinador)] as FrontEnd
}

component "Módulo 8: Asignación de Aulas" {
    [Servicio de Infraestructura\n(infraSvc1)] as InfraSvc
    
    database "Base de Datos de\nInfraestructura" as DB
    database "Caché de Horarios" as Cache
}

interface "API REST Infraestructura\n(POST/PUT/DELETE /recintos)" as API_Infra
InfraSvc -up- API_Infra

FrontEnd ..> API_Infra : HTTP/S (Alta, edición o baja de recintos)

InfraSvc --> DB : Persiste identificador, edificio, tipo y estado
InfraSvc --> Cache : Invalida catálogo de recintos activos

note right of InfraSvc
  Gestiona aulas teóricas (AUL-TEO)
  y auditorios (AUD-CEN) (RF-01).
end note

@enduml
```

![Diagrama de Componentes UC04 del Módulo 8: Aulas](resources/imgs/m8_aulas/Diagrama_componentes_caso4.jpeg)

#### Descripción
- **Actores:** El Administrador / Coordinador opera exclusivamente desde el *Front-End* consumiendo `API REST Infraestructura (POST/PUT/DELETE /recintos)` para dar de alta, modificar o dar de baja aulas teóricas (`AUL-TEO`) y auditorios (`AUD-CEN`).
- **Servicios y Persistencia:** El *Servicio de Infraestructura (`infraSvc1`)* valida y persiste los datos estructurales (identificador, edificio, tipo de espacio y estado de disponibilidad) en la *Base de Datos de Infraestructura* e invalida los registros correspondientes en la *Caché de Horarios* para mantener sincronizado el catálogo activo.

---

### UC05: Gestionar capacidad y recursos disponibles

```plantuml
@startuml UC05_Componentes_Gestionar_Capacidad_Recursos
title Diagrama de Componentes - UC05: Gestionar capacidad y recursos disponibles

skinparam componentStyle uml2
skinparam linetype ortho
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam component {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam package {
    BackgroundColor #F8FAFC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam database {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam interface {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

package "Actores" {
    [Navegador Web / App Móvil\n(Administrador / Coordinador)] as FrontEnd
}

component "Módulo 8: Asignación de Aulas" {
    [Servicio de Infraestructura\n(infraSvc1)] as InfraSvc
    
    database "Base de Datos de\nInfraestructura" as DB
    database "Caché de Horarios" as Cache
}

interface "API REST Recursos y Aforo\n(PATCH /recintos/{id}/recursos)" as API_Rec
InfraSvc -up- API_Rec

FrontEnd ..> API_Rec : HTTP/S (Actualizar aforo y equipamiento)

InfraSvc --> DB : Actualiza CAP-AUL, proyectores, PCs, mobiliario
InfraSvc --> Cache : Actualiza metadatos del espacio en caché

note right of DB
  Almacena límite CAP-AUL
  e inventario técnico (RF-02).
end note

@enduml
```

![Diagrama de Componentes UC05 del Módulo 8: Aulas](resources/imgs/m8_aulas/Diagrama_componentes_caso5.jpeg)

#### Descripción
- **Actores:** El Administrador / Coordinador accede a `API REST Recursos y Aforo (PATCH /recintos/{id}/recursos)` desde el *Front-End* para configurar el límite máximo de alumnos permitido (`CAP-AUL`) y el inventario técnico de cada recinto.
- **Servicios y Persistencia:** El *Servicio de Infraestructura (`infraSvc1`)* actualiza la capacidad y los recursos instalados (proyectores, computadoras, mobiliario) en la *Base de Datos de Infraestructura* y refresca los metadatos del espacio en la *Caché de Horarios*.

---

### UC06: Asignar y coordinar espacios

```plantuml
@startuml UC06_Componentes_Asignar_Espacios
title Diagrama de Componentes - UC06: Asignar y coordinar espacios

skinparam componentStyle uml2
skinparam linetype ortho
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam component {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam package {
    BackgroundColor #F8FAFC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam database {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam queue {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam interface {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

package "Actores / Módulos" {
    [Navegador Web / App Móvil\n(Administrador / Coordinador)] as FrontEnd
    [Módulo de Inscripciones] as ModInscripciones
    [Módulo Calendario de Exámenes] as ModExamenes
}

component "Módulo 8: Asignación de Aulas" {
    [Servicio de Asignación y Reservas\n(reserSvc1)] as ReserSvc
    [Validador de Disponibilidad y Aforo\n(validSvc1)] as ValidSvc
    [Servicio de Infraestructura\n(infraSvc1)] as InfraSvc

    interface "IValidacion (UC07)" as IVal
    interface "IInfraestructura" as IInf

    ValidSvc -up- IVal
    InfraSvc -up- IInf

    ReserSvc ..> IVal : <<include>>
    ReserSvc ..> IInf : <<use>>

    database "Base de Datos de\nInfraestructura" as DB
    database "Caché de Horarios" as Cache
    queue "Cola de Eventos" as Queue
    [Servicio de Notificaciones] as NotifSvc
}

interface "API REST Asignaciones\n(POST /asignaciones)" as API_Asig
ReserSvc -up- API_Asig

FrontEnd ..> API_Asig : HTTP/S (Asignar grupo/evento a aula)
ModInscripciones ..> API_Asig : HTTP/REST (Confirmación clase)
ModExamenes ..> API_Asig : HTTP/REST (Confirmación examen)

ReserSvc --> DB : Guarda asignación y bloquea horario
ReserSvc --> Cache : Actualiza cuadrícula de ocupación
ReserSvc --> Queue : Publica evento de asignación confirmada
Queue --> NotifSvc : Notifica a docente, alumnos y módulos

note right of ValidSvc
  Incluye validación obligatoria
  de traslapes y aforo (UC07).
end note

@enduml
```

![Diagrama de Componentes UC06 del Módulo 8: Aulas](resources/imgs/m8_aulas/Diagrama_componentes_caso6.jpeg)

#### Descripción
- **Actores / Módulos:** El Administrador / Coordinador (desde el *Front-End*) y los módulos externos de *Inscripciones* y *Calendario de Exámenes* envían solicitudes de confirmación a `API REST Asignaciones (POST /asignaciones)`.
- **Orquestación y Mensajería:** El *Servicio de Asignación y Reservas (`reserSvc1`)* consulta el catálogo mediante `IInfraestructura` y ejecuta obligatoriamente la validación de traslapes y aforo (`<<include>>`) a través de `IValidacion` en el *Validador de Disponibilidad y Aforo (`validSvc1`)*. Una vez aprobada, persiste el bloqueo en la *Base de Datos de Infraestructura*, actualiza la *Caché de Horarios* y emite un evento a la *Cola de Eventos* para que el *Servicio de Notificaciones* avise a docentes, alumnos y subsistemas.

---

### UC07: Validar disponibilidad (sin sobrecupos ni empalmes)

```plantuml
@startuml UC07_Componentes_Validar_Disponibilidad
title Diagrama de Componentes - UC07: Validar disponibilidad (sin sobrecupos ni empalmes)

skinparam componentStyle uml2
skinparam linetype ortho
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam component {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam package {
    BackgroundColor #F8FAFC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam database {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam interface {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

package "Invocador Interno / Externo" {
    [Servicio de Asignación y Reservas\n(reserSvc1)] as ReserSvc
    [Módulo de Alumnos] as ModAlumnos
}

component "Módulo 8: Validación en Tiempo Real (< 5s)" {
    [Validador de Disponibilidad y Aforo\n(validSvc1)] as ValidSvc
    [Servicio de Infraestructura\n(infraSvc1)] as InfraSvc

    interface "IInfraestructura" as IInf
    InfraSvc -right- IInf
    ValidSvc ..> IInf : <<use>>

    database "Base de Datos de\nInfraestructura" as DB
    database "Caché de Horarios" as Cache
}

interface "IValidacion\n(RF-03, RF-04, RNF-01)" as IVal
ValidSvc -up- IVal

ReserSvc ..> IVal : Valida antes de asignar/modificar
ModAlumnos ..> IVal : Valida aforo para cambio de grupo

ValidSvc --> Cache : Consulta rápida de bloques ocupados
ValidSvc --> DB : Verifica traslapes de horario (RF-03)
InfraSvc --> DB : Obtiene capacidad máxima CAP-AUL (RF-04)

note right of ValidSvc
  Tiempo de respuesta garantizado
  en menos de 5 segundos (RNF-01).
end note

@enduml
```

![Diagrama de Componentes UC07 del Módulo 8: Aulas](resources/imgs/m8_aulas/Diagrama_componentes_caso7.jpeg)

#### Descripción
- **Invocadores:** Este componente es consumido internamente por el *Servicio de Asignación y Reservas (`reserSvc1`)* antes de confirmar o modificar una reserva, y externamente por el *Módulo de Alumnos* para verificar cupo disponible ante solicitudes de cambio de grupo, a través de `IValidacion`.
- **Lógica de Validación:** El *Validador de Disponibilidad y Aforo (`validSvc1`)* cruza en menos de 5 segundos (**RNF-01**) la ocupación actual en la *Caché de Horarios* y la *Base de Datos de Infraestructura* para evitar empalmes horarios (**RF-03**), mientras consulta `IInfraestructura` para comprobar que el número de personas previstas no supere la capacidad máxima `CAP-AUL` (**RF-04**).

---

### UC08: Modificar o cancelar asignación de espacio

```plantuml
@startuml UC08_Componentes_Modificar_Cancelar_Asignacion
title Diagrama de Componentes - UC08: Modificar o cancelar asignación de espacio

skinparam componentStyle uml2
skinparam linetype ortho
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam titleFontColor #1A2530
skinparam ArrowColor #336699
skinparam ArrowFontColor #1A2530

skinparam component {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam package {
    BackgroundColor #F8FAFC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam database {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam queue {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam interface {
    BackgroundColor #DAE8FC
    BorderColor #6C8EBF
    FontColor #1A2530
}
skinparam note {
    BackgroundColor #FFF2CC
    BorderColor #D6B656
    FontColor #1A2530
}

package "Actores" {
    [Navegador Web / App Móvil\n(Administrador / Coordinador)] as FrontEnd
}

component "Módulo 8: Asignación de Aulas" {
    [Servicio de Asignación y Reservas\n(reserSvc1)] as ReserSvc
    [Validador de Disponibilidad y Aforo\n(validSvc1)] as ValidSvc

    interface "IValidacion\n(Solo si modifica)" as IVal
    ValidSvc -up- IVal
    ReserSvc ..> IVal : <<use>>

    database "Base de Datos de\nInfraestructura" as DB
    database "Caché de Horarios" as Cache
    queue "Cola de Eventos" as Queue
    [Servicio de Notificaciones] as NotifSvc
}

interface "API REST Gestión Reservas\n(PUT/DELETE /asignaciones/{id})" as API_Mod
ReserSvc -up- API_Mod

FrontEnd ..> API_Mod : HTTP/S (Reasignar horario/aula o liberar)

ReserSvc --> DB : Actualiza parámetros o libera bloque
ReserSvc --> Cache : Libera / actualiza disponibilidad en caché
ReserSvc --> Queue : Publica evento de cambio o cancelación
Queue --> NotifSvc : Notifica reubicación o cancelación

note right of ReserSvc
  Si se cancela, libera el aula
  inmediatamente sin revalidar.
end note

@enduml
```

![Diagrama de Componentes UC08 del Módulo 8: Aulas](resources/imgs/m8_aulas/Diagrama_componentes_caso8.jpeg)

#### Descripción
- **Actores:** El Administrador / Coordinador interactúa desde el *Front-End* con `API REST Gestión Reservas (PUT/DELETE /asignaciones/{id})` para reasignar el horario o recinto de una reserva existente, o bien para cancelarla y liberar el espacio.
- **Flujo y Persistencia:** El *Servicio de Asignación y Reservas (`reserSvc1`)* invoca a `IValidacion` únicamente si se trata de una modificación de parámetros (**RF-09**); si es una cancelación, libera directamente el bloque en la *Base de Datos de Infraestructura* y en la *Caché de Horarios*, publicando finalmente el cambio en la *Cola de Eventos* para que el *Servicio de Notificaciones* comunique la actualización.
