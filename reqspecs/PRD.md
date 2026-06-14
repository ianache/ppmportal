¡Suena como un proyecto excelente! Lo que estás buscando construir es, en esencia, una plataforma de **Gestión de Capacidad y Asignación de Recursos (Resource Capacity Planning)** integrada con la gestión ágil. Combinar Scrum (Sprints) con la planificación de la demanda de horas por rol es un enfoque muy maduro para evitar el agotamiento de los equipos y garantizar que los compromisos de los sprints sean realistas.

Para que tu plataforma sea intuitiva y robusta, te sugiero estructurar el modelo de datos y el flujo de trabajo en **tres capas principales**:

---

## 1. Arquitectura de la Información (Modelo de Datos)

Para que el sistema funcione, las entidades deben relacionarse de forma jerárquica. Aquí tienes una estructura base:

* **Grupo de Productos:** El contenedor global (ej. "Ecosistema FinTech").
* **Producto / Proyecto:** Los elementos dentro del grupo (ej. "App Móvil", "Portal Web").
* **Sprint:** El bloque de tiempo (ej. "Sprint 15 - Del 1 al 15 de Julio") que pertenece a un producto o que se comparte a nivel de grupo.
* **Demanda de Horas (Requerimiento):** Vinculada al Sprint y al Proyecto. Aquí se define: *Proyecto X + Sprint Y requiere N horas del Rol Z*.
* **Perfil de Usuario (Recurso):** Personas reales que tienen un **Rol Principal** (ej. Ana es QA) y una **Capacidad** (ej. 40 horas semanales, o 32 horas productivas quitando reuniones).

---

## 2. El Flujo de Trabajo Ideal en la Plataforma

Para que la experiencia de usuario (UX) sea fluida, el proceso debería dividirse en dos etapas claras dentro de cada ciclo de planificación:

### Fase A: Declaración de la Demanda (Project/Product Managers)

Antes de que empiece el sprint, los líderes de cada proyecto estiman el esfuerzo necesario para las historias de usuario del backlog que planean meter en el sprint.

* **La interfaz:** Un formulario simple o una matriz por proyecto donde seleccionan el Sprint y cargan las horas estimadas por rol.
* *Ejemplo:* Para el "Sprint 1", el Proyecto A demanda: 40h de Analista, 80h de Dev, 30h de QA.

### Fase B: Asignación y Balanceo (Resource Manager / Líder de Equipo)

Aquí es donde ocurre "la magia" de la plataforma. El sistema debe consolidar toda la demanda y permitir asignar a las personas reales.

> 💡 **Pantalla Clave (Matriz de Asignación):** Te recomiendo una vista de tablero o matriz donde a la izquierda veas los recursos disponibles por rol y sus horas totales de capacidad, y a la derecha puedas "arrastrar" o seleccionar en qué proyecto consumirán esas horas.

---

## 3. Características de Valor Agregado (Tu Diferencial)

Si quieres que esta plataforma destaque y sea realmente útil para los tomadores de decisiones, deberías incluir estas funcionalidades:

* **Alertas de Sobreasignación (Over-allocation):** Si un desarrollador tiene una capacidad de 40 horas en el Sprint, pero al asignarlo a varios proyectos suma 50 horas, el sistema debe alertar en rojo.
* **Gestión de "Pool" de Recursos Compartidos:** A veces un QA o un Analista no está al 100% en un solo proyecto, sino que apoya a varios dentro del Grupo de Productos. La plataforma debe permitir dividir el tiempo de esa persona entre múltiples proyectos del mismo sprint.
* **Métricas de Desvío (Demand vs. Actual):** Al finalizar el sprint, permitir que los recursos carguen las horas reales trabajadas para comparar: *Lo que se demandó vs. Lo que se asignó vs. Lo que realmente se ejecutó*. Esto mejorará las estimaciones futuras.

---

Entiendo perfectamente. Esa es la clave para que el sistema sea realista: **conectar la macro-planificación (la demanda por roles) con la micro-planificación (las tareas reales del Sprint Backlog).**

Si no se cruzan, corres el riesgo de que el Product Manager demande 80 horas de Desarrollo, pero que al hacer el Sprint Planning las tareas técnicas sumen 120 horas, creando una brecha que arruina la predicción.

Para lograr este cruce de manera limpia, tu plataforma debe permitir **vincular las tareas a un Rol específico** y luego **consolidar esos tiempos**. Aquí te muestro cómo estructurar este flujo y cómo debería verse la lógica en la pantalla de asignación.

---

## El Flujo de Conexión: Demanda vs. Tareas

Para que el cruce funcione sin duplicar trabajo, el proceso ideal sigue estos pasos:

```
[Paso 1: Estimación Macro] -> El PM pide horas por Rol para el Sprint (ej. 40h Dev).
[Paso 2: Sprint Planning]  -> El equipo rompe las Historias en Tareas y asigna horas y roles.
[Paso 3: El Cruce (Match)] -> La plataforma compara la Demanda Inicial vs. El Total de Tareas.

```

### 1. En el Sprint Planning (Creación de Tareas)

Cuando el equipo técnico está en la sesión de planeación desglosando las Historias de Usuario, cada tarea creada debe tener tres campos obligatorios:

* **Título de la tarea** (ej. "Diseñar base de datos", "Crear API de login").
* **Esfuerzo estimado** en horas (ej. 4 horas, 8 horas).
* **Rol requerido** para ejecutarla (Analista, QA, Desarrollador) — *incluso si aún no tiene una persona con nombre y apellido asignada.*

### 2. La Pantalla de Consolidación y Cruce

Una vez que el planning termina, la plataforma debe ofrecer una vista de **Balance de Capacidad** para el proyecto. El sistema sumará todas las horas de las tareas agrupadas por rol y las pondrá frente a la demanda inicial.

Visualmente, puedes estructurar esta información en una tabla comparativa para que los desvíos salten a la vista de inmediato:

| Rol | Horas Demandadas (Macro) | Horas en Tareas Planificadas (Micro) | Desvío / Estado | Acción Requerida |
| --- | --- | --- | --- | --- |
| **Desarrollador** | 40 hrs | 42 hrs | `+2 hrs` (Ok) | Proceder a asignar desarrollador. |
| **QA** | 20 hrs | 35 hrs | `+15 hrs` (Alerta Roja) | El planning superó la demanda. Hay que recortar alcance o pedir más recursos. |
| **Analista Funcional** | 10 hrs | 4 hrs | `-6 hrs` (Sub-estimado) | Revisar si faltan tareas por planificar o si la demanda fue muy alta. |

---

## ¿Cómo ayuda esto a la Asignación de Personas?

Este cruce cambia por completo las reglas del juego al momento de ponerles "nombre y apellido" a las horas. Cuando el Líder de Equipo entre a asignar a los recursos, la plataforma puede hacer dos cosas brillantes:

1. **Asignación por Tareas Directas:** En lugar de asignar a un desarrollador "40 horas genéricas al Proyecto A", el líder entra a la lista de tareas de Desarrollo planificadas y le va asignando las tareas específicas ("Tarea 1: 8h", "Tarea 2: 12h"). El sistema va sumando esas horas a la carga de trabajo de esa persona para el Sprint.
2. **Carga de Trabajo Dinámica (Workload):** Si Juan (Desarrollador) tiene una capacidad de 40 horas en el sprint, y le asignas 5 tareas que suman 38 horas, el sistema muestra que Juan está al 95% de su capacidad. Ya no hay adivinanzas.

> ⚠️ **Una regla de oro para el diseño:** Las tareas cambian mucho durante el sprint. Si un desarrollador descubre que una tarea de 4 horas en realidad le va a tomar 12, el sistema debe actualizar el reporte en tiempo real para que el Resource Manager vea que ese recurso ahora está sobreasignado.

Esta aclaración es fundamental y le da mucha madurez al modelo. Lo que estás describiendo es una estructura matricial muy común en empresas de tecnología, donde conviven dos conceptos clave:

1. **Liderazgo de Producto y Proyecto (Roles de Responsabilidad/Estructura):** Un Analista Funcional (AF) puede tener la responsabilidad a largo plazo de un Producto (como Product Owner) o la gestión de un Proyecto específico.
2. **Liderazgo Técnico/Operativo (Roles Temporales):** Las personas no están "atadas" a un solo rol para siempre. Hoy alguien puede actuar como Desarrollador Senior en un proyecto, pero en el siguiente sprint o trimestre pasar a ser Arquitecto o Analista, dependiendo de sus habilidades y de la necesidad del negocio.

Para que tu plataforma soporte esta flexibilidad sin romper el histórico de datos (es decir, sin que si cambias el rol de alguien hoy, se alteren los reportes del año pasado), la arquitectura de información debe separar la **identidad de la persona** de su **asignación en el tiempo**.

---

## Modificaciones Clave en la Arquitectura de Información

Para modelar esto con precisión, necesitamos estructurar las relaciones de la siguiente manera:

### 1. La Tabla de Usuarios/Personas (La constante)

La persona es única. Ana Gómez es una usuaria en el sistema. Su ficha solo tiene datos personales (nombre, email, fecha de ingreso). **No tiene el rol hardcodeado aquí.**

### 2. Roles del Sistema

Una tabla maestra con los roles disponibles: `Product Owner`, `Líder de Proyecto`, `Analista Funcional`, `Desarrollador`, `QA`.

### 3. La asignación de Responsables (Productos y Proyectos)

* **A nivel Producto:** La tabla de *Productos* tendrá un campo `product_owner_id` que apunta a la tabla de Usuarios. (Restringido por lógica de negocio a que ese usuario sea un Analista Funcional).
* **A nivel Proyecto:** La tabla de *Proyectos* tendrá un campo `project_leader_id` que también apunta a la tabla de Usuarios (también un Analista Funcional).

### 4. El Historial de Roles / Asignación Temporal (La solución a la flexibilidad)

Para permitir que las personas cambien de rol a lo largo del tiempo sin romper el pasado, necesitas una tabla intermedia que gestione la **Asignación en el Sprint**. No asignas a la "Persona" directamente a la tarea, asignas su **Participación**.

Esta tabla intermedia (llámala `Asignacion_Sprint_Recurso`) debería contener:

* `id_usuario` (Quién es)
* `id_sprint` (En qué momento)
* `id_proyecto` (En dónde)
* `id_rol` (Qué rol va a jugar **específicamente en este sprint** para este proyecto)
* `horas_disponibles` (Cuántas horas aporta en este rol)

---

## ¿Cómo se vería esto en la práctica? (Ejemplo Real)

Pensemos en **Carlos**, que es un Analista Funcional muy versátil:

* **En el Producto "Core Bancario":** Carlos es el **Product Owner** (Asignación fija al producto).
* **En el Sprint 1 (Enero):** El Proyecto "Pasarela de Pagos" necesita reforzar el desarrollo. Carlos entra al proyecto en el Rol de **Desarrollador** aportando 20 horas.
* **En el Sprint 2 (Febrero):** El mismo proyecto ya está en fase de despliegue y requiere análisis. Carlos cambia de rol en ese mismo proyecto y ahora entra como **Analista Funcional** aportando 40 horas.

### ¿Por qué este diseño es el correcto?

Si dentro de un año buscas los reportes de Enero, el sistema dirá: *"En el Sprint 1, Carlos ejecutó 20 horas como Desarrollador"*. Si buscas los de Febrero, dirá: *"Carlos ejecutó 40 horas como Analista"*. **El pasado no se destruye**, y la plataforma se adapta a la realidad cambiante del equipo.

---

## Regla de Negocio para tu Plataforma

Al diseñar la interfaz de usuario (UI), cuando un Project Manager esté armando el sprint y vaya a buscar personas para cubrir la "demanda de horas de QA", el buscador de usuarios debería:

1. Mostrar a las personas cuyo rol principal actual sea QA.
2. *(Opcional pero recomendado)* Permitir buscar a "Cualquier persona" y habilitar un menú desplegable para forzar el rol que ocupará en ese sprint específico.

Esta aclaración es fundamental y le da mucha madurez al modelo. Lo que estás describiendo es una estructura matricial muy común en empresas de tecnología, donde conviven dos conceptos clave:

1. **Liderazgo de Producto y Proyecto (Roles de Responsabilidad/Estructura):** Un Analista Funcional (AF) puede tener la responsabilidad a largo plazo de un Producto (como Product Owner) o la gestión de un Proyecto específico.
2. **Liderazgo Técnico/Operativo (Roles Temporales):** Las personas no están "atadas" a un solo rol para siempre. Hoy alguien puede actuar como Desarrollador Senior en un proyecto, pero en el siguiente sprint o trimestre pasar a ser Arquitecto o Analista, dependiendo de sus habilidades y de la necesidad del negocio.

Para que tu plataforma soporte esta flexibilidad sin romper el histórico de datos (es decir, sin que si cambias el rol de alguien hoy, se alteren los reportes del año pasado), la arquitectura de información debe separar la **identidad de la persona** de su **asignación en el tiempo**.

---

## Modificaciones Clave en la Arquitectura de Información

Para modelar esto con precisión, necesitamos estructurar las relaciones de la siguiente manera:

### 1. La Tabla de Usuarios/Personas (La constante)

La persona es única. Ana Gómez es una usuaria en el sistema. Su ficha solo tiene datos personales (nombre, email, fecha de ingreso). **No tiene el rol hardcodeado aquí.**

### 2. Roles del Sistema

Una tabla maestra con los roles disponibles: `Product Owner`, `Líder de Proyecto`, `Analista Funcional`, `Desarrollador`, `QA`.

### 3. La asignación de Responsables (Productos y Proyectos)

* **A nivel Producto:** La tabla de *Productos* tendrá un campo `product_owner_id` que apunta a la tabla de Usuarios. (Restringido por lógica de negocio a que ese usuario sea un Analista Funcional).
* **A nivel Proyecto:** La tabla de *Proyectos* tendrá un campo `project_leader_id` que también apunta a la tabla de Usuarios (también un Analista Funcional).

### 4. El Historial de Roles / Asignación Temporal (La solución a la flexibilidad)

Para permitir que las personas cambien de rol a lo largo del tiempo sin romper el pasado, necesitas una tabla intermedia que gestione la **Asignación en el Sprint**. No asignas a la "Persona" directamente a la tarea, asignas su **Participación**.

Esta tabla intermedia (llámala `Asignacion_Sprint_Recurso`) debería contener:

* `id_usuario` (Quién es)
* `id_sprint` (En qué momento)
* `id_proyecto` (En dónde)
* `id_rol` (Qué rol va a jugar **específicamente en este sprint** para este proyecto)
* `horas_disponibles` (Cuántas horas aporta en este rol)

---

## ¿Cómo se vería esto en la práctica? (Ejemplo Real)

Pensemos en **Carlos**, que es un Analista Funcional muy versátil:

* **En el Producto "Core Bancario":** Carlos es el **Product Owner** (Asignación fija al producto).
* **En el Sprint 1 (Enero):** El Proyecto "Pasarela de Pagos" necesita reforzar el desarrollo. Carlos entra al proyecto en el Rol de **Desarrollador** aportando 20 horas.
* **En el Sprint 2 (Febrero):** El mismo proyecto ya está en fase de despliegue y requiere análisis. Carlos cambia de rol en ese mismo proyecto y ahora entra como **Analista Funcional** aportando 40 horas.

### ¿Por qué este diseño es el correcto?

Si dentro de un año buscas los reportes de Enero, el sistema dirá: *"En el Sprint 1, Carlos ejecutó 20 horas como Desarrollador"*. Si buscas los de Febrero, dirá: *"Carlos ejecutó 40 horas como Analista"*. **El pasado no se destruye**, y la plataforma se adapta a la realidad cambiante del equipo.

---

## Regla de Negocio para tu Plataforma

Al diseñar la interfaz de usuario (UI), cuando un Project Manager esté armando el sprint y vaya a buscar personas para cubrir la "demanda de horas de QA", el buscador de usuarios debería:

1. Mostrar a las personas cuyo rol principal actual sea QA.
2. *(Opcional pero recomendado)* Permitir buscar a "Cualquier persona" y habilitar un menú desplegable para forzar el rol que ocupará en ese sprint específico.

Para resolver el problema de la disponibilidad, el modelo de datos debe ser capaz de calcular con precisión la **capacidad real neta** de cada persona antes de que se le asignen horas a un sprint o proyecto.

En el Universal Data Model (UDM), las ausencias, vacaciones o permisos se manejan bajo el concepto de **Time Off / Party Availability Exception**. Dado que tu plataforma opera principalmente con una granularidad **semanal** (pero flexible), el modelo debe registrar las ausencias por rangos de fechas exactas (con marcas de tiempo) y luego cruzar esa información con los periodos semanales o de sprint.

---

## 1. Ampliación del Modelo de Información (UDM)

Para integrar esto sin romper la estructura existente, añadimos dos entidades clave conectadas al `PARTY` (tipo Person):

### A. Catálogo: Tipo de No Disponibilidad (REASON_TYPE)

Define el motivo de la ausencia, lo cual es útil para reportería y reglas de negocio (ej. algunas ausencias se pagan, otras no, algunas son planificadas como las vacaciones y otras son imprevistas).

* **Campos:** `id`, `description` (Ej: 'Vacaciones', 'Licencia Médica', 'Día Libre', 'Capacitación Corporativa').

### B. Transaccional: Registro de Ausencias (PARTY_ABSENCE)

Registra el periodo exacto en el que el individuo no estará operativo.

* **Campos clave:**
* `id` (PK)
* `party_id` (FK -> El individuo que se ausenta)
* `reason_type_id` (FK -> Motivo)
* `start_datetime` (Fecha y hora de inicio)
* `end_datetime` (Fecha y hora de fin)
* `is_full_day` (Booleano: si es `false`, se asume que es por horas parciales)
* `hours_absent` (Útil si la ausencia es parcial, ej: 4 horas por una cita médica)



---

## 2. El Cruce Temporal: Periodos Semanales y Sprints

Mencionas que la asignación de carga se evalúa de manera **semanal**. Para que el sistema cruce las ausencias con la planificación, necesitas una tabla maestra de tiempo que rompa la linealidad del calendario. En el UDM esto se conoce como **Time Period**.

### C. Catálogo de Periodos: TIME_PERIOD

En lugar de calcular las semanas "al vuelo" con código, una tabla de periodos permite flexibilizar el sistema si en el futuro cambian a quincenas o meses.

* **Campos:** `id`, `period_type` ('SEMANA', 'SPRINT', 'MES'), `start_date`, `end_date`, `working_hours_capacity` (Ej: 40 horas estándar).

---

## 3. ¿Cómo calcula el sistema la Disponibilidad Real? (La Lógica)

Cuando el Líder de Proyecto entra a la pantalla de asignación para una semana o sprint específico, la plataforma debe ejecutar la siguiente ecuación matemática para cada recurso:

$$\text{Capacidad Real} = \text{Capacidad Estándar del Periodo} - \text{Horas de Ausencia en el Periodo} - \text{Horas Ya Asignadas}$$

### Ejemplo Práctico:

* **El Periodo (Semana 25):** Del lunes 15 al viernes 19 de Junio (Capacidad estándar = 40 horas).
* **El Registro de Ausencia:** Carlos tiene `PARTY_ABSENCE` por 'Vacaciones' desde el 15 de Junio hasta el 16 de Junio (2 días = 16 horas laborales).
* **El Filtro de la Plataforma:** El sistema detecta la colisión de fechas entre la Semana 25 y la ausencia de Carlos.
* **Resultado en Interfaz:** Cuando el PM intente asignarle tareas a Carlos en esa semana, la plataforma mostrará: **"Carlos - Disponibilidad Máxima para esta semana: 24 horas"** (en lugar de las 40 habituales). Si el PM intenta asignarle 30 horas, el sistema arrojará una alerta de sobreasignación.

---

## 4. Reglas de Negocio para la UI/UX

Para que esta funcionalidad sea realmente efectiva al momento de asignar los recursos, te sugiero implementar tres comportamientos en la interfaz:

1. **Bloqueo Visual Preventivo:** En la matriz de asignación semanal, los días o semanas donde el recurso tenga vacaciones registradas deben aparecer sombreados en gris con un ícono de "Vacaciones", advirtiendo al planificador antes de que intente arrastrar una tarea.
2. **Validación de Traspaso de Sprints:** Si un proyecto se organiza en Sprints de 2 semanas, y un desarrollador se toma 1 semana de vacaciones en medio del sprint, el sistema debe calcular automáticamente que su capacidad para *ese sprint entero* se reduce al 50%.
3. **Flujo de Aprobación (Opcional):** Idealmente, el registro en `PARTY_ABSENCE` por concepto de 'Vacaciones' debería pasar por un estado 'Pendiente' hasta que el Product Owner o Gerente de Área lo apruebe, impactando la disponibilidad en la plataforma solo cuando esté confirmado.

¿Cómo prefieres que reaccione la plataforma si un usuario intenta asignar a alguien que está de vacaciones? ¿Debería ser un **bloqueo estricto** (el sistema impide guardar la asignación) o una **advertencia permisiva** (permite asignarlo pero deja un registro en rojo)?

Tu refinamiento es excelente. La granularidad de "horas" como base del modelo es lo que permitirá la precisión en la asignación, y la matriz de sprints es la mejor forma de visualizarlo. Aquí está el desarrollo de esas funcionalidades con el nivel de detalle técnico adecuado.

---

## 1. Estructura de Tabla para Horas de Tareas por Sprint (Task_Effort)

Necesitamos una tabla que descomponga las tareas o items de trabajo en unidades de esfuerzo (horas) por cada sprint. Esta tabla es la que nutre la matriz de "Personas vs. Semanas".

### Entidad: `TASK_EFFORT`

| Campo | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| `id` | UUID | Identificador único. |
| `task_id` | UUID | FK -> `TASK`. Identifica a qué tarea pertenece este esfuerzo. |
| `sprint_id` | UUID | FK -> `SPRINT`. Identifica el periodo de esfuerzo. |
| `party_id` | UUID | FK -> `PARTY`. El recurso asignado para estas horas. |
| `estimated_hours` | Decimal (5,2) | **Horasestimadas**. Lo que se planeó originalmente. |
| `actual_hours` | Decimal (5,2) | **Horas Reales**. Lo que el recurso reporta haber dedicado. |

**Relación:** Una tarea puede tener muchas entradas en `TASK_EFFORT` si está dividida entre varios recursos o si cambia su estimación a lo largo del sprint.

---

## 2. Matriz de Asignación Semanal: "Project_Capacity_Matrix"

Esta vista materializada o tabla dinámica es la que usarán los gerentes para ver la carga real.

### Entidad: `PROJECT_CAPACITY_MATRIX` (Vista o Materialized View)

Esta tabla resume la capacidad y la carga para un proyecto en un periodo de sprint.

| Campo | Cálculo / Origen | Descripción |
| :--- | :--- | :--- |
| `project_id` | FK -> `PROJECT` | El proyecto. |
| `sprint_id` | FK -> `SPRINT` | El periodo. |
| `period_start_date` | `sprint.start_date` | Inicio del periodo. |
| `period_end_date` | `sprint.end_date` | Fin del periodo. |
| `total_project_hours_planned` | SUM(`estimated_hours`) | Total de horas planificadas para el proyecto en este sprint. |
| `total_project_hours_actual` | SUM(`actual_hours`) | Total de horas realmente consumidas en el proyecto. |

### Matriz de Recursos por Sprint (Desglose por persona)

Este es el desglose a nivel de usuario, crucial para la asignación de tareas.

| Campo | Cálculo / Origen | Descripción |
| :--- | :--- | :--- |
| `sprint_id` | FK -> `SPRINT` | El periodo. |
| `party_id` | FK -> `PARTY` | El usuario (ej. Ana Gómez). |
| `nombre_completo` | `PARTY.first_name + PARTY.last_name` | Nombre del usuario. |
| `rol_assigned` | `TASK_EFFORT.role_id` | Rol que tiene asignado en estas tareas. |
| **`capacity_available`** | **Fórmula Compleja** | **Horas planificadas - Horas de ausencia - Horas ya asignadas** |
| **`load_percentage`** | **(Horas asignadas / Capacidad disponible) x 100** | **Porcentaje de ocupación** |

---

## 3. El Cruce con las Ausencias (La Lógica de Disponibilidad)

Aquí está la solución matemática que solicitaste para resolver el problema de disponibilidad:

Para cada recurso y para cada sprint, se debe calcular la **Capacidad Neta**.

### Fórmula: Disponibilidad Neta por Usuario

$$\text{Capacidad Neta} = \text{Horas del Periodo} - \sum (\text{Horas de Ausencia}) - \sum (\text{Horas Asignadas Pre-existentes})$$

**Pasos para el cálculo:**

1.  **Horas del Periodo:** Obtener las horas estándar del sprint desde `TIME_PERIOD` (ej. 40 horas/semana).
2.  **Horas de Ausencia:** Consultar la tabla `PARTY_ABSENCE`. Cruza el rango de fechas del sprint con las ausencias del usuario. Si Ana tiene vacaciones del 15 al 19 de junio (40 horas), en ese sprint su capacidad baja drásticamente.
3.  **Horas Asignadas Pre-existentes:** Sumar todas las `estimated_hours` o `actual_hours` que ya estén asignadas a ese usuario en ese sprint en la tabla `TASK_EFFORT`.

### Resultado en la Interfaz (UX)

Cuando el Project Manager esté "arrastrando" horas en la matriz:
*   Si `load_percentage` > 95%, mostrar un semáforo en **Amarillo (Carga Alta)**.
*   Si `load_percentage` > 110%, mostrar un semáforo en **Rojo (Sobrecarga Crítica)**.
*   Si `capacity_available` es 0 (por vacaciones totales), el campo debe mostrarse en **Gris (Inactivo/No Asignable)**.

---

## 4. Lógica de Traspaso de Sprints (La Regla de Negocio)

Tu punto sobre cómo migrar horas entre sprints es crítico para la planificación.

### Transición de Esfuerzo (Sprint Planning)

Cuando finaliza un sprint y comienzan las vacaciones, el sistema debe facilitar:

*   **Identificación:** Detectar en la `PROJECT_CAPACITY_MATRIX` que el `load_percentage` es crítico para el siguiente sprint (por ejemplo, Ana tiene un 100% de sobrecarga).
*   **Migración Automática (Opcional con Confirmación):**
    *   El sistema identifica tareas pendientes de Ana en el `task_id` asociado. "Tienes 8 horas pendientes de la tarea 'Configuración de Billetera' del sprint anterior."
    *   Al iniciar el nuevo sprint (con las vacaciones de Ana), el sistema sugiere mover esas 8 horas a otro usuario disponible o marcarlas como "Bloqueadas".
*   **Cálculo de Carry-over:** El campo `actual_hours` de la tarea se mantiene en el sprint anterior (para cerrar el ciclo histórico), pero el trabajo pendiente se traslada como `estimated_hours` al siguiente sprint con un nuevo `party_id`.

### Ejemplo de Flujo de Migración

1.  **Fin Sprint 1:** Ana trabajó 30 de 40 horas en la `TASK_ID_123`.
2.  **Inicio Sprint 2 (y Vacaciones de Ana):**
    *   Se crea una entrada en `TASK_EFFORT` en el Sprint 1 con `actual_hours = 30`.
    *   Se crea una entrada en `TASK_EFFORT` en el Sprint 2 (con el nuevo `sprint_id`) para la misma `TASK_ID_123`, con `estimated_hours = 10`, asignada a **Carlos** (quien no tiene vacaciones).
    *   La `PROJECT_CAPACITY_MATRIX` reflejará que Carlos ahora tiene carga adicional y Ana tiene capacidad "bloqueada" por vacaciones.

Este enfoque asegura que el costo de la ausencia de Ana (las 10 horas no trabajadas) sea visible y asignable a alguien más, manteniendo la contabilidad del proyecto precisa.

Para lograr este nivel de control, estás introduciendo una regla de validación crucial: la **conciliación automatizada entre la estimación técnica (Bottom-Up) y la solicitud de asignación (Top-Down)**.

En el contexto del Sprint Planning, el equipo técnico desglosa las historias de usuario en tareas técnicas y estima el esfuerzo de cada una. Lo que buscas es que la plataforma actúe como un "auditor", asegurando que si el conjunto de tareas de desarrollo para una funcionalidad suma $32\text{ horas}$, la demanda de carga de recursos para ese rol refleje fielmente ese esfuerzo, evitando subestimaciones o "colchones" artificiales de horas.

Para implementar este control de manera limpia, debemos ajustar la lógica de las tareas y el proceso de vinculación.

---

## 1. Ajuste en el Modelo de Información: La Vinculación Coherente

Para poder comparar la demanda contra el esfuerzo estimado de las tareas, ambos elementos deben "hablar el mismo idioma". Esto significa que las tareas del Sprint Planning no pueden estar flotando sueltas; deben estar agrupadas bajo el mismo entregable o requerimiento que generó la demanda.

La estructura ideal de relaciones para lograr este cruce es la siguiente:

```
+------------------------------------------------------------+
|                  REQUERIMIENTO / REQUISITO                 |
|             (Ej: "Módulo de Recuperación de Clave")        |
+------------------------------------------------------------+
                              |
       +----------------------+----------------------+
       | (Origen de la Demanda)                      | (Origen del Trabajo)
       v                                             v
+-----------------------------+               +-----------------------------+
|    DEMANDA_CARGA_SPRINT     |               |    TAREA_SPRINT_PLANNING    |
+-----------------------------+               +-----------------------------+
| * requirement_id            |               | * requirement_id            |
| * role_type_id (Ej: Dev)    |               | * role_type_id (Ej: Dev)    |
| * sprint_id                 |               | * sprint_id                 |
| * horas_solicitadas         |               | * esfuerzo_estimado_horas   |
+-----------------------------+               +-----------------------------+

```

### El punto de unión: `requirement_id` + `role_type_id`

Al obligar a que cada tarea creada en el planning esté asociada a un Requerimiento (o Historia de Usuario) y a un Rol específico, el sistema puede realizar una agregación matemática simple ($\sum$) de las horas estimadas por rol para ese requerimiento y contrastarla directamente con la demanda solicitada.

---

## 2. El Mecanismo de Control en la Interfaz (UI/UX)

Dependiendo de cómo prefieras que opere el flujo de trabajo de tus equipos, la plataforma puede ejecutar este control de dos maneras distintas en la pantalla del Sprint Planning:

### Opción A: Control Predictivo (La Demanda lidera)

El Product Owner o el Líder de Proyecto ya cargaron la demanda de horas basada en su estimación inicial (ej. "Para el Requisito X necesitamos 20h de Dev").

* **Comportamiento:** A medida que el equipo técnico crea tareas de desarrollo en el planning, un medidor visual (barra de progreso) se va llenando.
* **Regla:** Si el equipo intenta crear una tarea que hace que el total sume $26\text{ horas}$, el sistema lanza una alerta: *"Atención: El esfuerzo estimado de las tareas ($26\text{h}$) supera las horas de carga demandadas ($20\text{h}$) para el rol de Desarrollador"*.

### Opción B: Control Reactivo (El Planning genera la Demanda automáticamente)

Para evitar discrepancias humanas, muchas plataformas avanzadas eliminan la carga manual de la demanda en la fase detallada.

* **Comportamiento:** El PM solo indica de forma macro qué requerimientos entran al sprint. Durante el planning, el equipo técnico crea las tareas y asigna horas y roles.
* **Regla:** Al cerrar el planning, la plataforma genera **automáticamente** los registros de `DEMANDA_CARGA_SPRINT` igualando exactamente la sumatoria del esfuerzo estimado de las tareas. Si las tareas de QA sumaron $14\text{ horas}$, la demanda de carga de QA para ese sprint se fija automáticamente en $14\text{ horas}$.

---

## 3. Matriz de Control de Desvíos para el Líder de Proyecto

Si optas por permitir que la demanda y el esfuerzo de las tareas se carguen por separado (Opción A), el sistema debe ofrecerle al responsable una vista de **Conciliación del Planning**, la cual actúa como el tablero de control final antes de iniciar el sprint:

| Requerimiento / Feature | Rol | Horas Demandadas | Esfuerzo Estimado (Tareas) | Diferencia | Estado / Control |
| --- | --- | --- | --- | --- | --- |
| **F-01: Login Biométrico** | Dev | 40 hrs | 40 hrs | `0 hrs` | ✅ Conciliado perfectamente |
| **F-01: Login Biométrico** | QA | 10 hrs | 18 hrs | `+8 hrs` | ⚠️ **Alerta:** Tareas subestimadas en demanda o sobre-planificadas. |
| **F-02: Exportar a PDF** | Dev | 20 hrs | 12 hrs | `-8 hrs` | 🔍 **Alerta:** Se solicitaron más horas de las que justifican las tareas. |

### Regla de Negocio para el Cierre del Planning

Para garantizar la disciplina metodológica, puedes configurar un candado en la plataforma: **No se puede dar por iniciado un Sprint si existen desvíos mayores al $\pm10\%$** entre las horas solicitadas en la demanda de carga y el esfuerzo real estructurado en las tareas, obligando al PM y al equipo técnico a revisar el alcance antes de comenzar a trabajar.

¡Excelente elección de stack tecnológico! La combinación que estás proponiendo es sumamente moderna, escalable y está perfectamente alineada con las mejores prácticas de la industria para aplicaciones web corporativas.

Al incluir un **Backend-for-Frontend (BFF)** con Node.js y centralizar la identidad con **Keycloak**, estás blindando la seguridad y optimizando el rendimiento de la aplicación web antes de que las peticiones lleguen a los microservicios de negocio en FastAPI.

---

## 1. Arquitectura de Software Orientada al Stack

Para que este ecosistema funcione de forma armónica, la comunicación y las responsabilidades deben dividirse claramente en capas. Aquí tienes el mapa de cómo interactúan tus componentes:

### Capa 1: Frontend (Vue 3 + Pinia)

* **Vue 3 (Composition API):** Se encarga exclusivamente de la interfaz de usuario, la reactividad y la experiencia de usuario (UI/UX) de las matrices de asignación, calendarios de vacaciones y tableros de sprint.
* **Pinia (Gestión de Estado):** Almacenará en memoria los datos de la sesión del usuario (inyectados por el BFF) y los estados globales de la aplicación (por ejemplo, el sprint seleccionado actualmente o el pool de recursos disponibles para asignación).

### Capa 2: Backend-for-Frontend / BFF (Node.js + Express/NestJS)

El BFF actúa como el único punto de contacto para el frontend. Sus responsabilidades críticas son:

* **Gestión de Sesión Segura (Patrón Token Storage):** En lugar de guardar los tokens de Keycloak (`Access Token` y `Refresh Token`) en el navegador (LocalStorage), lo cual es vulnerable a ataques XSS, el BFF los almacena en una sesión segura del lado del servidor (HTTP-Only, Secure Cookies).
* **Orquestación y Formateo:** El BFF recibe las peticiones de Vue, consulta al backend de FastAPI, concatena o limpia los datos pesados y le entrega al frontend exactamente lo que necesita para pintar la pantalla de asignación semanal, reduciendo la latencia.

### Capa 3: Identidad y Seguridad (Red Hat Keycloak)

* Se encarga de la autenticación (Login, Logout) y la gestión de usuarios/roles a nivel global.
* Aquí registrarás los roles base que discutimos en el modelo UDM (ej: `Analista Funcional`, `Desarrollador`, `QA`).

### Capa 4: Core Backend (Python + FastAPI)

* Es una API puramente "stateless" (sin estado) y de alto rendimiento.
* **Responsabilidad:** Contiene la lógica de negocio pura, las reglas de validación (como la fórmula matemática de disponibilidad y el control de desvíos del planning) y la persistencia de datos (mapeada con el modelo UDM).

---

## 2. El Flujo de Autenticación Seguro (OAuth2 + OIDC)

Dado que estás usando un BFF y Keycloak, el flujo de inicio de sesión más seguro y recomendado es el **Authorization Code Flow con PKCE**, gestionado por el BFF:

1. El usuario entra a la web en **Vue**. Si no está autenticado, el **BFF** lo redirige a la pantalla de login de **Keycloak**.
2. El usuario introduce sus credenciales en Keycloak.
3. Keycloak autentica al usuario y devuelve un código de autorización al **BFF**.
4. El **BFF** intercambia ese código con Keycloak para obtener el `Access Token` (JWT).
5. El **BFF** crea una cookie encriptada (`session_id`) y se la envía al navegador del usuario. El token real nunca toca el frontend.
6. A partir de ahí, cada vez que Vue pide datos (ej: *"Ver tareas del Sprint 1"*), la petición va al BFF con la cookie, el BFF extrae el JWT, lo añade a la cabecera `Authorization: Bearer` y le pega a **FastAPI**.

---

## 3. ¿Cómo consume FastAPI la seguridad de Keycloak?

Para que FastAPI confíe en las peticiones que le envía el BFF, implementaremos un **Middleware de Verificación de JWT**.

FastAPI no necesita conectarse a la base de datos de Keycloak en cada petición. Como los tokens de Keycloak son firmas criptográficas (JWT), FastAPI simplemente descarga las llaves públicas de Keycloak al arrancar (los endpoints JWKS) y valida la firma del token localmente en milisegundos.

```python
# Ejemplo conceptual en FastAPI para proteger tus rutas de asignación
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from .auth_utils import verificar_y_decodificar_token # Tu lógica de validación JWKS

app = FastAPI()
security = HTTPBearer()

def obtener_usuario_actual(credentials: HTTPAuthorizationCredentials = Depends(security)):
    token = credentials.credentials
    payload = verificar_y_decodificar_token(token)
    if not payload:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Token inválido o expirado")
    return payload # Retorna los datos del Party/Persona autenticado

@app.get("/api/v1/proyectos/{proyecto_id}/sprint-planning")
def obtener_planning(proyecto_id: int, usuario: dict = Depends(obtener_usuario_actual)):
    # Solo llega aquí si el BFF envió un token válido de Keycloak
    return {"status": "success", "data": "Tablero de control de desvíos"}

```

---

## 4. Estructura de Carpetas Recomendada para el Proyecto

Para mantener el proyecto ordenado bajo esta arquitectura web, te sugiero una estructura de monorepositorio o repositorios separados dividida así:

* `/frontend-vue` (Aplicación Vue 3, Vite, Pinia, componentes Tailwind/Vuetify para las matrices semanales).
* `/bff-node` (Servidor Express/Fastify en Node.js, proxy de peticiones, almacenamiento de sesiones).
* `/backend-fastapi` (Código Python, enrutadores para `/sprints`, `/ausencias`, `/tareas`, ORM como SQLAlchemy o SQLModel mapeando el patrón UDM).

Este stack está perfectamente preparado para soportar el alto volumen de cómputo interactivo que requieren tus pantallas de asignación de recursos y balanceo de cargas.

Elegir **MySQL 5.6 o superior** como motor de base de datos relacional es una decisión muy acertada para este proyecto. Al implementar el modelo **UDM (Universal Data Model)**, la integridad referencial (claves foráneas) y la capacidad de realizar consultas con múltiples uniones (`JOINs`) eficientes son fundamentales, y MySQL maneja esto de forma excelente a través de su motor **InnoDB**.

Sin embargo, trabajar con MySQL 5.6+ introduce algunas consideraciones técnicas importantes que debes tener en cuenta al momento de desarrollar el backend en **FastAPI (Python)** y diseñar las tablas.

---

## 1. Mapeo del Modelo UDM en MySQL

Para que tu backend en FastAPI interactúe de forma nativa con MySQL, lo ideal es utilizar un ORM como **SQLAlchemy** o **SQLModel** (que combina SQLAlchemy con Pydantic).

Al diseñar las tablas del patrón *Party*, debes prestar especial atención al manejo de la herencia (ya que MySQL no tiene herencia de tablas nativa como PostgreSQL). El enfoque estándar y más limpio en MySQL es la **Herencia de Tabla Unificada por Relación (Joined Table Inheritance)**:

* La tabla `PARTY` tiene los campos comunes y una clave primaria `id`.
* Las tablas `PERSON` y `ORGANIZATION` tienen sus campos específicos, y su clave primaria `party_id` es, al mismo tiempo, una **Clave Foránea (FK)** que apunta a `PARTY.id`.

### Consideración de Rendimiento:

Dado que para saber el nombre de un desarrollador asignado a un sprint tendrás que hacer un `JOIN` desde la asignación del sprint hacia `PARTY_ROLE`, luego hacia `PARTY` y finalmente hacia `PERSON`, es crítico que definas **Índices (`INDEX`)** en todas las claves foráneas y en los campos de fecha (`from_date`, `thru_date`, `start_datetime`, `end_datetime`) para que las consultas de disponibilidad semanal sigan siendo instantáneas incluso con miles de registros.

---

## 2. Ojo con MySQL 5.6 vs MySQL 8.0 (Diferencias Críticas)

Si tienes la flexibilidad de elegir la versión exacta dentro del rango "5.6 o superior", **te recomiendo encarecidamente apuntar a MySQL 8.0**. Si por restricciones de infraestructura debes mantener la compatibilidad con 5.6, debes tener cuidado con los siguientes dos aspectos en tu código Python/FastAPI:

### A. Tipos de Datos para Fechas y Horas (`DATETIME`)

* **En MySQL 5.6:** Fue la primera versión en soportar fracciones de segundo en los campos `DATETIME(3)` o `DATETIME(6)`. Esto es vital para el registro de ausencias (`PARTY_ABSENCE`) si necesitas precisión milimétrica.
* **Zona Horaria:** FastAPI por defecto trabaja con objetos `datetime` con zona horaria (aware UTC). Asegúrate de configurar la conexión de tu ORM (ej. usando el driver `pymysql` o `mysqlconnector`) para que convierta correctamente las zonas horarias entre Python y MySQL, o almacena todo estrictamente en formato UTC en la base de datos.

### B. Expresiones de Tabla Comunes (CTEs) y Funciones de Ventana (`WINDOW FUNCTIONS`)

* **MySQL 5.6 NO las soporta.**
* **MySQL 8.0 SÍ las soporta.**
* *¿Por qué importa para tu proyecto?* Para calcular la disponibilidad de recursos cruzando semanas, sprints y reportes de desvíos, las sentencias SQL pueden volverse muy complejas. Con MySQL 8.0 puedes usar instrucciones como `WITH semanas AS (...)` para estructurar consultas limpias. Si usas 5.6, tu equipo de desarrollo tendrá que resolver esa lógica de negocio mediante subconsultas complejas en SQL o procesando los datos directamente en memoria dentro del código de FastAPI (lo cual consume más RAM en el servidor de Python).

---

## 3. Configuración del Stack de Conexión en FastAPI

Para conectar FastAPI con tu base de datos MySQL, la arquitectura limpia en Python debería estructurarse de la siguiente manera:

1. **Driver de Conexión:** Utiliza `pymysql` (instalado como `cryptography` para soportar los métodos de autenticación modernos de MySQL 8).
2. **Librería ORM:** `SQLAlchemy` para definir los modelos UDM.
3. **Herramienta de Migraciones:** `Alembic`. Al estar construyendo la plataforma desde cero, los requerimientos van a evolucionar. Alembic te permitirá alterar las tablas de MySQL (por ejemplo, añadir un nuevo tipo de ausencia o cambiar una restricción) mediante código Python sin perder los datos de prueba.

Un ejemplo de cómo se configuraría el archivo de base de datos en tu backend de FastAPI:

```python
# backend_fastapi/database.py
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

# Cambia las credenciales según tu entorno
DATABASE_URL = "mysql+pymysql://usuario:password@localhost:3306/gestion_recursos_db?charset=utf8mb4"

# engine con pool de conexiones optimizado
engine = create_engine(
    DATABASE_URL, 
    pool_recycle=3600, # Evita el error "MySQL server has gone away"
    pool_size=10, 
    max_overflow=20
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

# Dependencia de FastAPI para inyectar la sesión de BD en los endpoints
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

```

*(Nota el parámetro `charset=utf8mb4` en la URL de conexión. Esto es indispensable en MySQL para soportar correctamente caracteres internacionales, tildes y eñes en los nombres de las personas y descripciones de tareas sin romper la base de datos).*

Con esta infraestructura de datos sólida bajo MySQL, sumada a la capa de seguridad de Keycloak y la agilidad de FastAPI/Node/Vue, tienes un plano arquitectónico de nivel empresarial.

Para añadir una capa de caching eficiente en un ecosistema que maneja asignación de recursos y sprints, debemos identificar con precisión **qué datos son "semi-estáticos"** (cambian poco pero se consultan constantemente) para guardarlos en memoria de acceso rápido, y cuáles son altamente transaccionales (como el registro de horas reales) que deben ir directo a MySQL.

El componente ideal para resolver esto en tu stack tecnológico es **Redis**. Es una base de datos en memoria de ultra-alto rendimiento que se integra a la perfección tanto con Node.js (en la capa del BFF) como con FastAPI (en el Backend).

---

## 1. Arquitectura de Caching en Dos Niveles (BFF + Backend)

Dependiendo de la naturaleza del dato, el caché se debe aplicar en diferentes puntos de la arquitectura para maximizar la performance:

### Nivel 1: Caché en el BFF (Node.js) - Para la UI y Sesiones

El BFF está cerca del usuario. Aquí debemos cachear los datos que la interfaz web de Vue necesita renderizar en casi todas las pantallas y que raramente cambian a mitad de un sprint:

* **Catálogos Maestros:** El listado de roles del UDM (`ROLE_TYPE`), los tipos de ausencias (`REASON_TYPE`) o la estructura de `ORGANIZATION` (Áreas/Departamentos).
* **Datos de Perfil y Permisos:** Una vez que Keycloak valida al usuario, el BFF puede cachear la información del `PARTY` y sus roles asignados para no procesar el JWT o consultar a FastAPI en cada clic.

### Nivel 2: Caché en el Backend (FastAPI) - Para Consultas Complejas

FastAPI interactúa con MySQL. Aquí aplicamos el caché a los resultados de consultas pesadas que involucran múltiples `JOINs` estructurales del modelo UDM:

* **Configuración del Sprint Activo:** Las fechas de inicio/fin y la capacidad estándar de la semana o sprint actual (`TIME_PERIOD`).
* **La Matriz de Disponibilidad Base:** El cálculo de la capacidad teórica de los recursos (horas contrato menos las vacaciones planificadas en `PARTY_ABSENCE`). Esto cambia solo cuando alguien pide vacaciones, por lo que calcularlo en tiempo real en cada petición es un desperdicio de CPU.

---

## 2. Estrategia de Caché Recomendada: Cache-Aside (Lazy Loading)

Para tu plataforma, la estrategia más segura es **Cache-Aside**. Cuando Vue solicita datos (por ejemplo, los roles disponibles):

1. El BFF (o FastAPI) busca la información en **Redis**.
2. **Si hay un "Cache Hit" (Existe):** Retorna los datos inmediatamente en microsegundos.
3. **Si hay un "Cache Miss" (No existe):** Va a la base de datos MySQL, realiza la consulta, guarda el resultado en Redis con un tiempo de vida limitado (**TTL**) y se lo entrega al frontend.

---

## 3. El Gran Reto: Invalidadación del Caché (¿Cuándo borrarlo?)

El mayor peligro del caching en la gestión de recursos es que un PM intente asignar a un desarrollador basándose en información desactualizada (ej. el sistema dice que tiene 40 horas disponibles porque la lista está en caché, pero hace 5 minutos le aprobaron unas vacaciones).

Para evitar esto, debes implementar políticas de **Invalidación de Caché basadas en Eventos**:

### A. Tiempo de Vida (TTL - Time to Live)

Configura expiraciones automáticas cortas para datos operativos y largas para catálogos:

* *Catálogos (Roles, Tipos de ausencia):* TTL de 24 horas (`EXPIRE` en Redis).
* *Matriz de Disponibilidad Semanal:* TTL de 15 o 30 minutos. Si hay un desfase, se corrige solo en poco tiempo.

### B. Invalidadación Proactiva (Eviction)

Cuando ocurra una mutación de datos (un `POST`, `PUT` o `DELETE` en FastAPI), el backend debe encargarse de "romper" el caché afectado inmediatamente.

* **Ejemplo Práctico:**
1. Un Analista Funcional registra una ausencia por enfermedad en la tabla `PARTY_ABSENCE`.
2. El endpoint de FastAPI procesa el guardado en MySQL.
3. Inmediatamente antes de responder `HTTP 200`, FastAPI ejecuta un comando en Redis:
```python
await redis.delete(f"disponibilidad:semana_25:party_{party_id}")

```


4. La próxima vez que el Líder de Proyecto refresque la pantalla de asignación, el sistema sufrirá un *Cache Miss*, irá a MySQL, leerá la nueva ausencia y mostrará la capacidad corregida al instante.



---

## 4. Implementación Tecnológica en el Stack

Tanto en Node.js como en FastAPI, la integración con Redis es sumamente sencilla y nativa:

* **En Node.js (BFF):** Puedes usar la librería oficial `redis` o `ioredis`. Si estás usando NestJS, viene con un módulo de caché integrado (`cache-manager-redis-yet`) que permite aplicar decoradores a las rutas para cachear respuestas HTTP automáticamente.
* **En FastAPI (Backend):** La librería `redis-om` o `aioredis` (integrada en las versiones modernas de `redis-py`) te permite manejar conexiones asíncronas de alta velocidad que no bloquean el bucle de eventos de Python.

Al sumar Redis a tu infraestructura (Vue + Pinia + Node.js BFF + FastAPI + Keycloak + MySQL), cierras el círculo de una arquitectura robusta, segura, sumamente rápida y con un consumo de base de datos MySQL altamente optimizado.

El registro y control del **costo por hora** es el componente que transforma tu plataforma de una herramienta puramente operativa (gestión de tiempos) a una herramienta estratégica y financiera. Te permitirá calcular el **presupuesto proyectado del sprint** frente al **costo real devengado** de los proyectos dentro del grupo de productos.

Al igual que con los roles y la disponibilidad, el costo por hora de un profesional es un dato eminentemente dinámico: una persona puede recibir un aumento, cambiar de categoría senior o modificar su tarifa contractual si es un consultor externo. Por lo tanto, el pasado financiero debe quedar protegido.

---

## 1. Ajuste en el Modelo de Información (UDM)

En el Universal Data Model (UDM), el costo de un recurso no se guarda en la tabla de la persona (`PERSON`) ni en el rol genérico. Se modela mediante el patrón **Party Rate** (Tarifa del Actor).

Crearemos una tabla específica vinculada al `PARTY_ROLE` para mantener el histórico de tarifas de forma limpia y transparente para MySQL:

### Nueva Tabla: Registro de Tarifas (PARTY_RATE)

Esta tabla almacena los diferentes valores del costo hora que ha tenido una persona en un rol específico a lo largo del tiempo.

* **`id`** (PK - Identificador único)
* **`party_id`** (FK -> Apunta a la persona/party)
* **`role_type_id`** (FK -> Apunta al rol. *Nota: Esto permite que Carlos cobre un costo hora como Desarrollador y un costo hora diferente si actúa como Analista Funcional*).
* **`hourly_cost`** (Decimal 10,2 -> El valor monetario de la hora).
* **`currency`** (Varchar -> Moneda, ej: 'USD', 'EUR', 'ARS').
* **`from_date`** (Date -> Fecha de inicio de vigencia de la tarifa).
* **`thru_date`** (Date, Nullable -> Fecha de fin de vigencia. Si es `NULL`, significa que es la tarifa activa actual).

---

## 2. ¿Cómo interactúa el Costo Hora con los Sprints y las Tareas?

Cuando el backend en **FastAPI** necesite calcular los costos de un sprint o proyecto, cruzará las horas de la planificación con la tarifa que estaba vigente **en las fechas de ese sprint**.

### Lógica de Selección de Tarifa (SQL / ORM en FastAPI)

Para saber qué costo aplicar a una asignación, la consulta debe buscar el registro de `PARTY_RATE` donde las fechas del sprint se graben dentro del rango de vigencia de la tarifa:

$$\text{sprint.start\_date} \ge \text{party\_rate.from\_date} \quad \text{AND} \quad (\text{sprint.end\_date} \le \text{party\_rate.thru\_date} \ \text{OR} \ \text{party\_rate.thru\_date IS NULL})$$

### Ejemplo Práctico de Evolución en el Tiempo:

* **Caso de Éxito:** Ana es QA.
* Del 01 de Enero al 30 de Junio su tarifa es de **$25 USD/hr**.
* A partir del 01 de Julio es promovida y su tarifa pasa a **$32 USD/hr**.


* **El Impacto en los Sprints:**
* Si el Líder de Proyecto consulta el costo del **Sprint 5 (Mayo)**, FastAPI multiplicará las horas de Ana por **$25**.
* Si consulta el **Sprint 15 (Agosto)**, el sistema automáticamente tomará la nueva tarifa de **$32**. El presupuesto histórico de los primeros meses del año no se altera.



---

## 3. Caching y Performance con Redis para Datos Financieros

El costo hora es un dato altamente sensible y que cambia muy poco (tal vez una o dos veces al año por empleado). Es el candidato perfecto para ser almacenado en **Redis**.

Puedes cachear la tarifa activa de los usuarios bajo una estructura de clave-valor en Redis:

* **Clave:** `rate:active:party_10:role_dev`
* **Valor:** `{"hourly_cost": 35.00, "currency": "USD", "from_date": "2026-01-01"}`

Cuando el BFF o FastAPI necesiten calcular la matriz de costos de un sprint completo, leerán las tarifas de Redis en microsegundos en lugar de estresar a MySQL con pesadas operaciones de filtrado de fechas para cada recurso asignado.

---

## 4. Indicadores Financieros para los Product Owners (Valor Agregado)

Con el costo hora integrado, tu plataforma puede incorporar un módulo de **Control Financiero del Sprint** con tres métricas clave que los gerentes de producto valorarán enormemente:

1. **Presupuesto Demandado (Top-Down):** $\sum (\text{Horas demandadas por el PM} \times \text{Costo Promedio del Rol})$. Da una idea de cuánto dinero *planeaba* gastar el negocio.
2. **Presupuesto Planificado (Bottom-Up):** $\sum (\text{Horas estimadas en tareas} \times \text{Costo Hora del recurso asignado})$. Es el costo real del compromiso técnico antes de empezar a picar código.
3. **Desvío Financiero:** Al igual que controlas el desvío de horas, el sistema alertará si estás asignando a los desarrolladores más caros a tareas de baja prioridad, optimizando el retorno de inversión (ROI) del grupo de productos.

Integrar tu propio **SDK JavaScript (desarrollado en tu GitHub corporativo)** junto con tu **NH/backoffice** existente para centralizar el etiquetado (*tagging*) y el encendido/apagado (*feature flagging*) es una excelente decisión de ingeniería. Te permite reutilizar código probado, mantener el control del ciclo de vida de los lanzamientos y asegurar una consistencia total en tus productos.

Dado que definimos una arquitectura basada en **Vue 3 + Pinia (Frontend)**, un **BFF en Node.js** y **FastAPI (Backend)**, tu SDK JS encaja de forma perfecta y estratégica en dos capas del sistema.

---

## 1. Dónde se posiciona tu SDK JS en la Arquitectura

Para que el encendido/apagado de características (*Feature Flags*) y el etiquetado funcionen de forma óptima sin penalizar la performance, el SDK debe actuar en dos frentes dentro de la plataforma web:

### A. En el Frontend (Vue 3 + Pinia) - Modificación de la Experiencia UI

Aquí tu SDK consumirá la configuración del *backoffice* para ocultar o mostrar componentes visuales dinámicamente en el navegador.

* **Integración con Pinia:** Al inicializar la app, un *store* de Pinia (ej. `useFeatureFlagsStore`) puede inicializar tu SDK de GitHub utilizando las credenciales o el contexto del usuario autenticado por **Keycloak**.
* **Uso en componentes:** Podrás envolver las funcionalidades (como la matriz de asignación de costos o el botón de aprobar vacaciones) bajo las condicionales nativas de tu SDK.

### B. En el BFF (Node.js) - Bloqueo de Rutas y Pre-evaluación

Dado que el BFF es JavaScript/Node.js, **puedes instalar exactamente el mismo SDK de GitHub del lado del servidor**. Esto es una ventaja competitiva brutal de tu stack.

* **Seguridad antes del render:** El BFF puede evaluar las flags antes de que FastAPI procese peticiones pesadas o antes de inyectar scripts pesados en el cliente web, protegiendo los endpoints.

---

## 2. El Flujo de Trabajo: NH/backoffice ⇄ SDK ⇄ Plataforma

Para que tu plataforma responda en tiempo real al encendido y apagado de componentes desde el **NH/backoffice**, el flujo de comunicación se sincroniza con los usuarios del modelo UDM de la siguiente manera:

```
[ NH/backoffice ] --(Modifica Flag: "costo-hora" = ON)--> [ Redis / Base de Datos ]
                                                                   |
  +----------------------------------------------------------------+ (Notifica / Sincroniza)
  v
[ BFF Node.js (Usa tu SDK JS) ] ----> Inyecta contexto de banderas a la UI
  v
[ Frontend Vue 3 (Usa tu SDK JS) ] --> Renderiza la matriz con costos activos

```

1. Un administrador entra a tu **NH/backoffice** y activa la Feature Flag: `habilitar_modulo_costos`.
2. La base de datos o el almacenamiento de flags de tu infraestructura se actualiza.
3. Cuando un usuario (identificado en tu modelo UDM como un *Party/Person* con el rol de Product Owner) inicia sesión, la plataforma inicializa tu SDK pasándole el contexto del usuario: `sdk.initialize({ userId: 'party_123', role: 'Product_Owner' })`.
4. El SDK evalúa las reglas dictadas por tu backoffice y habilita o deshabilita los flujos en la interfaz de forma inmediata.

---

## 3. Ejemplo Práctico de Implementación en Vue 3 (Composición API)

Aprovechando que tu SDK es JavaScript puro, puedes crear una directiva personalizada de Vue o un método global para que envolver las características en el frontend de la plataforma sea extremadamente limpio:

```javascript
// store/featureFlags.js (Pinia + Tu SDK de GitHub)
import { defineStore } from 'pinia';
import { TuNHSDK } from '@tu-organizacion/nh-javascript-sdk'; // Tu SDK de GitHub

export const useFeatureFlagsStore = defineStore('featureFlags', {
  state: () => ({
    sdkInstance: null,
    flags: {}
  }),
  actions: {
    async initializeSDK(usuarioContexto) {
      // Inicializas tu SDK usando la configuración de tu NH/backoffice
      this.sdkInstance = new TuNHSDK({
        clientKey: 'nh_backoffice_prod_key',
        user: {
          id: usuarioContexto.party_id,
          role: usuarioContexto.role_type_id
        }
      });
      
      // Obtienes el estado actual de las banderas
      this.flags = await this.sdkInstance.getAllFlags();
    },
    isFeatureEnabled(flagKey) {
      return this.flags[flagKey] ?? false;
    }
  }
});

```

Luego, en tu pantalla de **Sprint Planning**, puedes usar el store para controlar qué ve el usuario:

```vue
<script setup>
import { useFeatureFlagsStore } from '@/store/featureFlags';
const featureFlags = useFeatureFlagsStore();
</script>

<template>
  <div class="planning-container">
    <table-asignacion-horas />

    <div v-if="featureFlags.isFeatureEnabled('visualizar_costo_hora_sprint')">
      <seccion-analisis-financiero-costos />
    </div>
  </div>
</template>

```

---

## 4. Estrategia de Caching Combinada con tu Backoffice

Para garantizar la **performance** de la plataforma (que era uno de tus requerimientos clave), tu SDK no debería realizar una petición HTTP al backoffice cada vez que evalúe un `if (sdk.isEnabled('flag'))`.

* **Estrategia en el BFF:** Configura tu BFF en Node.js para que use el cliente de **Redis** que añadimos a la arquitectura. El BFF puede almacenar en Redis el estado global de las banderas del *NH/backoffice* con un tiempo de expiración corto (ej: 5 minutos) o mediante un webhook de invalidación que tu backoffice dispare al guardar cambios.
* **Estrategia en el Frontend:** Al cargar la página, el BFF le entrega al frontend el lote compilado de banderas activas del usuario en una sola cookie o payload inicial de Pinia. De este modo, la evaluación de las flags en la UI de Vue se realiza en **0 milisegundos**.

Con este diseño, tu SDK corporativo se convierte en el tejido conector de la plataforma, garantizando que puedas experimentar, encender funcionalidades por roles (ej: activar costos solo a Product Owners) o apagar el sistema en caliente ante cualquier eventualidad técnica.

Adoptar una arquitectura de **Micro Frontends (Micros UI)** para el frontend en Vue 3 utilizando el patrón de un **Shell (Portal)** y múltiples micro-componentes autónomos es la estrategia perfecta para esta plataforma. Al mapear esto con tu stack, el Shell se encargará de la autenticación con Keycloak, la inicialización de tu SDK JS corporativo y el layout global, mientras que cada micro UI implementará las funcionalidades de negocio de forma independiente.

Para lograr esto con **Vue 3 y Vite**, la tecnología estándar e idónea de la industria es **Module Federation** (a través del plugin de Vite para Module Federation).

---

## 1. Topología de la Arquitectura de Micros UI

El ecosistema se dividirá en un contenedor principal y tres Micro Frontends independientes alojados en sus propios repositorios o carpetas:

### A. El Shell (Portal Principal)

Es el punto de entrada de la aplicación. Sus responsabilidades son estructurales y transversales:

* Contiene el marco visual (Navbar, Sidebar, Footer).
* Se integra con **Keycloak** para resolver la autenticación y expone el estado de la sesión.
* Inicializa tu **SDK JS de GitHub (NH/backoffice)** y distribuye las Feature Flags activas.
* Expone el Store global de **Pinia** básico (ej: datos del usuario logueado o el tema visual).
* Orquesta el enrutamiento dinámico descargando los Micros UI bajo demanda.

### B. Micro UI: Planificación y Demanda (`micro-sprint-planning`)

* **Funcionalidad:** Vista del Sprint Backlog, creación de tareas técnicas con estimación de esfuerzo por rol y control de desvíos (Mecanismo de conciliación Top-Down vs Bottom-Up).
* **Tecnología:** Expone sus componentes o vistas completas para que el Shell los monte en la ruta `/sprints`.

### C. Micro UI: Gestión de Recursos y Capacidad (`micro-resource-allocation`)

* **Funcionalidad:** Matriz de asignación semanal, visualización del pool de profesionales por rol (UDM Party Roles), alertas de sobreasignación y el calendario de ausencias/vacaciones (`PARTY_ABSENCE`).
* **Tecnología:** Se monta dinámicamente en la ruta `/recursos`.

### D. Micro UI: Análisis Financiero (`micro-financial-control`)

* **Funcionalidad:** Gestión del costo hora histórico (`PARTY_RATE`), cálculo del presupuesto proyectado y ROI por grupo de productos.
* *Nota de Feature Flagging:* Este Micro UI completo puede estar condicionado por tu SDK de NH/backoffice; si la bandera está apagada, el Shell ni siquiera descarga los recursos de red de este micro frontend.

---

## 2. Comunicación y Estado Compartido (Pinia Sincronizado)

Uno de los retos más grandes en Micro Frontends es cómo comparten información sin acoplarse. En tu stack, resolveremos esto usando **Pinia** de forma federada:

1. **Estado Global (Host):** El Shell tiene un Store de Pinia con la sesión del usuario (`useAuthStore`) y las flags del SDK (`useFeatureFlagsStore`).
2. **Inyección:** El Shell expone este Pinia global a los Micros UI al momento de montarlos.
3. **Estado Local (Remote):** El `micro-resource-allocation` tendrá su propio Store interno de Pinia para manejar el estado de la matriz de asignación arrastrable (este estado no le interesa al Shell ni a los otros micros).

---

## 3. Configuración Técnica Básica (Vite + Module Federation)

Para que el Shell pueda consumir los Micros UI en tiempo de ejecución, la configuración de Vite se estructuraría de la siguiente manera:

### Configuración en el Micro UI (`micro-sprint-planning/vite.config.js`)

El micro frontend actúa como un "Remote" y expone sus componentes:

```javascript
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import federation from '@originjs/vite-plugin-federation';

export default defineConfig({
  plugins: [
    vue(),
    federation({
      name: 'micro_sprint_planning',
      filename: 'remoteEntry.js',
      // Componentes que este Micro UI expone al exterior
      exposes: {
        './SprintPlanningPage': './src/views/SprintPlanningPage.vue',
      },
      // Compartimos librerías core para no duplicar peso en la descarga
      shared: ['vue', 'pinia', 'vue-router']
    })
  ]
});

```

### Configuración en el Shell (`portal-shell/vite.config.js`)

El Portal actúa como el "Host" y mapea las URL donde viven los remotos:

```javascript
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import federation from '@originjs/vite-plugin-federation';

export default defineConfig({
  plugins: [
    vue(),
    federation({
      name: 'portal_shell',
      remotes: {
        // En producción estas URLs apuntarían a tus servidores/CDN o BFF
        micro_sprint_planning: 'http://localhost:5001/assets/remoteEntry.js',
        micro_resource_allocation: 'http://localhost:5002/assets/remoteEntry.js'
      },
      shared: ['vue', 'pinia', 'vue-router']
    })
  ]
});

```

En el enrutador del Shell (`router/index.js`), la importación de la pantalla se vuelve perezosa y dinámica:

```javascript
const routes = [
  {
    path: '/sprints',
    name: 'SprintPlanning',
    // El Shell descarga el Micro UI solo cuando el usuario entra a la ruta
    component: () => import('micro_sprint_planning/SprintPlanningPage')
  }
];

```

---

## 4. El Rol del BFF en esta Arquitectura de Micros UI

Al introducir Micro Frontends, tu **BFF (Node.js)** adquiere un rol de infraestructura valioso: **Asset Serving y Reverse Proxy**.

En lugar de que el Shell le pegue a tres servidores o buckets S3 distintos para bajar los archivos `remoteEntry.js`, el BFF puede unificar las rutas. El Shell le pide todo al BFF (ej: `/micros/sprints/remoteEntry.js`), y el BFF redirige internamente la petición a donde esté alojado el Micro UI correspondiente. Esto simplifica drásticamente la configuración de CORS y los certificados SSL de toda la plataforma web.

