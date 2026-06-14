## Documento de Especificación Arquitectónica y Funcional

### Plataforma de Gestión de Capacidad y Asignación de Recursos (Resource Capacity Planning)

---

## 1. Arquitectura de la Información y Modelo de Datos (UDM)

Para garantizar consistencia, escalabilidad y un registro histórico inalterable en una estructura matricial, la plataforma implementa una adaptación del **Universal Data Model (UDM)**. La premisa fundamental de este diseño es la separación estricta entre la **identidad inmutable de la persona** y sus **asignaciones operativas y financieras variables en el tiempo**.

```
    +-------------------------------------------------------------+
    |                            PARTY                            |
    |               (Identidad Base Cohesiva)                      |
    +-------------------------------------------------------------+
                                   |
         +-------------------------+-------------------------+
         | (Herencia por Relación JTI)                        |
         v                                                   v
  +--------------+                                   +--------------+
  |    PERSON    |                                   | ORGANIZATION |
  | (Datos Pers) |                                   | (Estruc/Área)|
  +--------------+                                   +--------------+
         |                                                   |
         +-------------------------+-------------------------+
                                   |
                                   v
    +-------------------------------------------------------------+
    |                         PARTY_ROLE                          |
    |          (Mapeo de Roles de Responsabilidad Fijos)          |
    +-------------------------------------------------------------+
                                   |
         +-------------------------+-------------------------+
         | (Asignaciones Temporales y Transaccionales)       |
         v                                                   v
  +-------------------------------+                 +-------------------------------+
  |   ASIGNACION_SPRINT_RECURSO   |                 |          PARTY_RATE           |
  | (Participación en el Sprint)  |                 | (Histórico de Costo por Hora) |
  +-------------------------------+                 +-------------------------------+

```

### 1.1. Capa de Identidad Estructural (Permanente)

* **`PARTY`:** Entidad contenedora global y punto de anclaje relacional. Genera un identificador único global (`UUID`) para cada actor del sistema.
* **`PERSON`:** Extensión directa de `PARTY` mediante herencia unificada por relación (**Joined Table Inheritance - JTI**). Su clave primaria (`party_id`) es una clave foránea (`FK`) hacia `PARTY.id`. Almacena atributos estrictamente personales e invariables respecto al rol (nombres, apellidos, correo electrónico institucional).
* **`ORGANIZATION`:** Extensión de `PARTY` mediante JTI para representar áreas, departamentos o unidades de negocio (ej. "Ecosistema FinTech", "Dirección de Ingeniería").
* **`ROLE_TYPE`:** Catálogo maestro con los roles del sistema (ej. `Product Owner`, `Líder de Proyecto`, `Analista Funcional`, `Desarrollador`, `QA`).
* **`PARTY_ROLE`:** Tabla de quiebre que asigna roles de responsabilidad estructural a un `PARTY` (ej. una `PERSON` asociada de forma fija al rol de `Analista Funcional`).

### 1.2. Capa Organizacional y Operativa (Macro-Planificación)

* **`PRODUCT_PROJECT`:** Entidad jerárquica. Un producto o proyecto pertenece a una `ORGANIZATION`. Posee campos mandatorios como `product_owner_id` y `project_leader_id` que apuntan a la tabla `PARTY` (restringidos por lógica de negocio a usuarios con roles estructurales aptos).
* **`TIME_PERIOD`:** Catálogo maestro que rompe la linealidad del calendario para agrupar el tiempo de forma lógica.
* *Campos clave:* `id` (UUID), `period_type` (`SEMANA`, `SPRINT`, `MES`), `start_date`, `end_date`, `working_hours_capacity` (capacidad estándar del periodo, ej: `40.00`).


* **`DEMANDA_CARGA_SPRINT`:** Registra las solicitudes de horas *Top-Down* por iniciativa. Define la relación: *Proyecto X + Sprint Y requiere N horas del Rol Z*.

### 1.3. Capa Transaccional Temporal y Financiera (Micro-Planificación)

Para que las modificaciones de roles o aumentos salariales actuales no alteren las métricas y auditorías del pasado, se implementan estructuras dinámicas delimitadas por rangos de fechas (`from_date`, `thru_date`):

* **`ASIGNACION_SPRINT_RECURSO`:** Abstrae la participación temporal. En lugar de asignar la persona a una tarea de forma directa, se registra su participación para un sprint y proyecto específico, forzando un rol operativo que puede diferir de su rol estructural.
* *Campos clave:* `id`, `party_id`, `sprint_id`, `project_id`, `role_type_id`, `horas_disponibles`.


* **`PARTY_RATE` (Registro de Tarifas Históricas):**
* *Campos clave:* `id`, `party_id`, `role_type_id`, `hourly_cost` (Decimal 10,2), `currency`, `from_date`, `thru_date` (Nullable).
* *Regla de Integridad:* La combinación de una persona y un rol operativo hereda el costo hora vigente donde se cumpla la condición:

$$\text{sprint.start\_date} \ge \text{party\_rate.from\_date} \quad \text{AND} \quad (\text{sprint.end\_date} \le \text{party\_rate.thru\_date} \ \text{OR} \ \text{party\_rate.thru\_date IS NULL})$$





---

## 2. Flujo de Trabajo Funcional y Mecanismos de Control

El ciclo de vida de la planificación mitiga el desvío entre las expectativas de negocio y la realidad técnica a través de un proceso coordinado de conciliación de demandas y un motor dinámico de disponibilidad.

```
+---------------------------------------------------------------------------------------------------+
| FASE A: Declaración de Demanda (Top-Down)                                                        |
| El PM define la necesidad estimada por rol en la iniciativa (ej. 40h de Dev para Sprint 1).       |
+---------------------------------------------------------------------------------------------------+
                                                 |
                                                 v
+---------------------------------------------------------------------------------------------------+
| FASE B: Sprint Planning y Desglose Técnico (Bottom-Up)                                            |
| El equipo técnico crea tareas detalladas imputando estimación y rol a cada una.                  |
+---------------------------------------------------------------------------------------------------+
                                                 |
                                                 v
+---------------------------------------------------------------------------------------------------+
| FASE C: Balanceo, Conciliación y Bloqueo de Capacidades                                          |
| Sistema valida el desvío (Top-Down vs Bottom-Up) y computa la disponibilidad neta real con Redis. |
+---------------------------------------------------------------------------------------------------+

```

### 2.1. Conciliación Coherente (Top-Down vs. Bottom-Up)

Para evitar "colchones artificiales" de horas o subestimaciones críticas, el sistema unifica los requerimientos y el trabajo técnico bajo el mismo idioma relacional: el `requirement_id` (Historia de Usuario o Feature) y el `role_type_id`.

#### Entidad de Esfuerzo Técnico: `TASK_EFFORT`

| Campo | Tipo de Dato | Restricción / Descripción |
| --- | --- | --- |
| `id` | UUID | Primary Key. |
| `task_id` | UUID | Foreign Key -> `TASK`. Tarea específica del sprint backlog. |
| `sprint_id` | UUID | Foreign Key -> `TIME_PERIOD` (Tipo SPRINT). |
| `party_id` | UUID | Foreign Key -> `PARTY` (Person). Recurso asignado. |
| `estimated_hours` | Decimal (5,2) | Esfuerzo estimado en la planeación técnica (*Micro*). |
| `actual_hours` | Decimal (5,2) | Esfuerzo real reportado post-ejecución (Timesheet). |

#### Matriz de Control de Desvíos del Planning

Al cierre del Sprint Planning, la plataforma consolida las horas agregadas por el equipo técnico ($\sum \text{estimated\_hours}$) frente a la demanda cargada originalmente por el Project Manager.

| Requerimiento / Feature | Rol | Horas Demandadas (Macro) | Esfuerzo Estimado (Micro) | Diferencia | Estado / Control |
| --- | --- | --- | --- | --- | --- |
| **F-01: Login Biométrico** | Dev | 40.00 hrs | 40.00 hrs | `0.00 hrs` | ✅ Conciliado perfectamente |
| **F-01: Login Biométrico** | QA | 10.00 hrs | 18.00 hrs | `+8.00 hrs` | ⚠️ **Alerta:** Tareas superan demanda. |
| **F-02: Exportar a PDF** | Dev | 20.00 hrs | 12.00 hrs | `-8.00 hrs` | 🔍 **Alerta:** Demanda sobre-dimensionada. |

> 🔒 **Regla de Negocio (Candado de Calidad):** No se permite la transición de estado de un Sprint a "Iniciado" si existen desvíos superiores al $\pm10\%$ entre la demanda declarada y el desglose de tareas técnicas en roles críticos. La plataforma obliga al PM a ajustar el alcance o rebalancear la demanda antes de habilitar el sprint.

### 2.2. Gestión de Excepciones de Disponibilidad: `PARTY_ABSENCE`

Para calcular la capacidad neta real de un recurso antes de asignarle tareas, el sistema procesa de forma transaccional las ausencias (vacaciones, licencias medicas, días libres).

* **`PARTY_ABSENCE`:** Registra marcas de tiempo exactas cruzadas con la identidad de la persona.
* *Campos:* `id` (PK), `party_id` (FK), `reason_type_id` (FK catálogo de motivos), `start_datetime`, `end_datetime`, `is_full_day` (Booleano), `hours_absent` (Decimal para ausencias parciales).



#### El Algoritmo de Capacidad Neta Real

Cuando el asignador visualiza la matriz de capacidad semanal, el backend ejecuta de forma síncrona para cada recurso la siguiente ecuación matemática fundamental:

$$\text{Capacidad Neta} = \text{Capacidad Estándar del Periodo} - \sum(\text{Horas de Ausencia}) - \sum(\text{Horas Asignadas Pre-existentes})$$

### 2.3. Lógica de Traspaso de Sprints (Carry-Over)

Al finalizar un periodo con tareas incompletas, el sistema automatiza el traspaso contable:

1. **Cierre Histórico:** El campo `actual_hours` se congela en el sprint que finaliza para salvaguardar la métrica de velocidad real.
2. **Migración de Remanente:** El esfuerzo pendiente se calcula de forma automática ($\text{estimated\_hours} - \text{actual\_hours}$). Se genera un nuevo registro en `TASK_EFFORT` asociado al siguiente `sprint_id`.
3. **Evaluación de Impacto por Vacaciones:** Si el recurso original entra en un periodo de ausencia en el nuevo sprint, el sistema marca el esfuerzo transferido con una alerta de **"Capacidad Bloqueada"**, sugiriendo mediante la interfaz gráfica la reasignación hacia un recurso sustituto con disponibilidad neta positiva.

---

## 3. Arquitectura Tecnológica y de Software

La plataforma se despliega bajo una topología distribuida de alta disponibilidad y desacoplamiento, diseñada específicamente para optimizar el rendimiento de operaciones matriciales reactivas en tiempo real.

```
+-----------------------------------------------------------------------------------+
| CAPA 1: CAPA DE PRESENTACIÓN (Micro Frontends en Vue 3 + Pinia)                   |
| - Portal Shell (Layout, Keycloak, NH-SDK)                                         |
| - Micros UI: Sprint Planning, Resource Allocation, Financial Control              |
+-----------------------------------------------------------------------------------+
                                         |
                                         v (Peticiones HTTP con Cookies Seguras)
+-----------------------------------------------------------------------------------+
| CAPA 2: BACKEND-FOR-FRONTEND / BFF (Node.js + Express/NestJS)                     |
| - Token Storage seguro (Cookie Session)  - Agregación y orquestación de payloads   |
+-----------------------------------------------------------------------------------+
                                         |
                       +-----------------+-----------------+
                       | (Proxy API)                       | (Caché Catálogos/Sesiones)
                       v                                   v
+-----------------------------------------+     +-----------------------------------+
| CAPA 3: CORE BACKEND (FastAPI / Python) |     | CAPA 4: CACHÉ EN MEMORIA (Redis)  |
| - Lógica de negocio e indicadores       | <-> | - Estados de Feature Flags        |
| - Motores de cálculo de disponibilidad  |     | - Matrices de capacidad teórica   |
+-----------------------------------------+     +-----------------------------------+
                       |
                       v (SQL Transactions - Drivers Asíncronos)
+-----------------------------------------------------------------------------------+
| CAPA 5: PERSISTENCIA RELACIONAL (MySQL 5.6+ / 8.0 con InnoDB)                      |
| - Integridad referencial mandatoria   - Almacenamiento histórico inmutable        |
+-----------------------------------------------------------------------------------+

```

### 3.1. Autenticación y Gestión de Sesión Segura (Keycloak + BFF)

Para blindar el entorno corporativo de vulnerabilidades como la inyección de scripts cruzados (**XSS**), el sistema delega la seguridad en un flujo **Authorization Code Flow con PKCE** administrado por el BFF en Node.js:

* El cliente web en Vue 3 nunca tiene contacto directo con los tokens criptográficos de Keycloak (`Access Token` y `Refresh Token`). No se almacena información de sesión en el `LocalStorage` ni en el `SessionStorage` del navegador.
* El BFF intercepta el código de autorización emitido por Keycloak, realiza el intercambio de llaves del lado del servidor y establece una cookie de sesión encriptada, con propiedades estrictas: `HTTP-Only`, `Secure` y `SameSite=Strict`.
* Para cada llamada subsiguiente realizada desde el Frontend, el BFF extrae el JSON Web Token (JWT) de la sesión del servidor, lo inyecta en la cabecera como un token de portador (`Authorization: Bearer <JWT>`) y realiza el relevo hacia los servicios de FastAPI.
* **FastAPI** valida la autenticidad de las firmas de manera local y descentralizada en milisegundos utilizando el protocolo de Llaves Públicas Web de Keycloak (**JWKS**).

### 3.2. Estrategia de Caching y Sincronización Reactiva (Redis)

Para mitigar el impacto en la base de datos relacional producto de las uniones requeridas por el modelo UDM, se acopla una estrategia de caché tipo **Cache-Aside (Lazy Loading)** soportada en **Redis**.

#### Segmentación de Datos en Memoria:

* **Caché Estática de Interfaz (TTL 24 Horas):** Catálogos maestros de `ROLE_TYPE`, `REASON_TYPE` y las estructuras de departamentos de `ORGANIZATION`.
* **Caché Operativa Dinámica (TTL 15 Minutos):** Resultados del motor de capacidad neta y matrices de disponibilidad teórica por sprint.

#### Invalidación de Caché Dirigida por Eventos (Eviction):

Cuando un usuario altera el estado del sistema mediante operaciones de mutación (`POST`, `PUT`, `DELETE`), el backend de FastAPI ejecuta una invalidación inmediata de las llaves comprometidas en Redis antes de confirmar la transacción HTTP:

```python
@app.put("/api/v1/ausencias/{ausencia_id}", status_code=status.HTTP_200_OK)
async def actualizar_ausencia(ausencia_id: UUID, datos: AusenciaUpdate, db: Session = Depends(get_db)):
    # 1. Mutación en la base de datos relacional MySQL
    ausencia_actualizada = orden_servicio_ausencias.update(db, id=ausencia_id, obj_in=datos)
    
    # 2. Invalidadación dirigida de la caché en Redis para romper la matriz afectada
    await redis_client.delete(f"capacidad:sprint:{datos.sprint_id}:party:{datos.party_id}")
    
    return {"status": "success", "data": ausencia_actualizada}

```

### 3.3. Configuración y Optimización del Motor MySQL

La base de datos relacional aprovecha las capacidades transaccionales del motor **InnoDB**:

* **Compatibilidad de Versión:** Si el despliegue se realiza bajo la rama MySQL 5.6, la lógica compleja de cálculo temporal se procesa directamente en la memoria de FastAPI mediante tipos de datos optimizados, evitando subconsultas anidadas. Bajo entornos MySQL 8.0, estas operaciones se delegan al motor de base de datos a través de Expresiones de Tabla Comunes (**CTEs**) y Funciones de Ventana.
* **Ajuste de Conexión en FastAPI (SQLAlchemy):** Se implementa una configuración preventiva para blindar las conexiones persistentes y mitigar excepciones de caída de hilos:

```python
engine = create_engine(
    DATABASE_URL,
    pool_recycle=3600,  # Recicla conexiones antes de que MySQL las cierre por inactividad
    pool_size=15,       # Cantidad base de conexiones activas en el pool
    max_overflow=25,    # Conexiones adicionales permitidas ante picos de demanda masivos
    connect_args={"charset": "utf8mb4"} # Soporte nativo para caracteres internacionales y tildes
)

```

---

## 4. Integración del SDK JavaScript Corporativo (NH/backoffice)

La inyección del SDK propietario (alojado en el GitHub de la organización) centraliza el control de lanzamiento de características (**Feature Flagging**) y el etiquetado (*tagging*) analítico, operando de forma nativa en el BFF de Node.js y el almacén global de Pinia en el Frontend.

```
                                  +---------------------------------------+
                                  |            NH/BACKOFFICE              |
                                  | (Consola Central de Feature Flags)    |
                                  +---------------------------------------+
                                                      |
                                                      v (Sincronización / Webhook)
                                  +---------------------------------------+
                                  |           REDIS ENTERPRISE            |
                                  |   (Espejo de Banderas en Tiempo Real) |
                                  +---------------------------------------+
                                                      |
                                   +------------------+------------------+
                                   |                                     |
                                   v                                     v
+-------------------------------------------------------+     +-------------------------------------------------------+
|                 BFF NODE.JS (SDK JS)                  |     |                VUE 3 FRONTEND (SDK JS)                |
| Evalúa flags del lado del servidor para proteger      |     | Consume payload inicial inyectado en Pinia para       |
| endpoints y enrutamiento antes del render de la app.  |     | encendido/apagado instantáneo de componentes en la UI. |
+-------------------------------------------------------+     +-------------------------------------------------------+

```

### 4.1. Estrategia de Carga Eficiente (Cero Latencia en UI)

Para cumplir con los requerimientos de alta performance y evitar peticiones HTTP recurrentes hacia el *backoffice* en cada condicional lógica, el SDK implementa una resolución híbrida:

1. **Evaluación en el BFF:** Durante el apretón de manos inicial del usuario, el BFF consulta las banderas activas del contexto en Redis (donde se encuentran en espejo con el backoffice).
2. **Inyección en Hidratación:** El BFF inyecta el lote de banderas resueltas en el HTML inicial de la aplicación.
3. **Consumo en Memoria:** El SDK en Vue 3 lee este payload y lo deposita en un almacén global de Pinia. La evaluación de los componentes en el navegador se realiza en **0 milisegundos**.

### 4.2. Implementación en Componentes de la Capa de Presentación

El SDK de GitHub se acopla directamente al flujo de inicialización del ecosistema, permitiendo un gobierno estricto sobre las características de valor agregado, como el módulo de costos financieros:

```javascript
// store/featureFlags.js - Inicialización del SDK Corporativo dentro de Pinia
import { defineStore } from 'pinia';
import { NHFeatureClient } from '@tu-organizacion/nh-javascript-sdk';

export const useFeatureFlagsStore = defineStore('featureFlags', {
  state: () => ({
    resolvedFlags: {},
    isInitialized: false
  }),
  actions: {
    async initializeWithContext(userPartyContext) {
      const client = new NHFeatureClient({
        apiKey: 'nh_prod_sec_key_4482',
        context: {
          userId: userPartyContext.party_id,
          role: userPartyContext.role_type_id,
          area: userPartyContext.organization_id
        }
      });
      
      this.resolvedFlags = await client.getLiveFlags();
      this.isInitialized = true;
    },
    hasAccess(flagKey) {
      return this.resolvedFlags[flagKey] === true;
    }
  }
});

```

En la capa visual de los componentes de Vue 3, las características condicionales se gobiernan a través de la reactividad del almacén:

```vue
<script setup>
import { useFeatureFlagsStore } from '@/store/featureFlags';
import TableAsignacionHoras from '@/components/TableAsignacionHoras.vue';
import SeccionAnalisisFinancieroCostos from '@/components/SeccionAnalisisFinancieroCostos.vue';

const featureFlags = useFeatureFlagsStore();
</script>

<template>
  <div class="planning-workspace">
    <table-asignacion-horas />

    <div v-if="featureFlags.hasAccess('visualizar_costo_hora_sprint')">
      <seccion-analisis-financiero-costos />
    </div>
  </div>
</template>

```

---

## 5. Estrategia de Micro Frontends (Micros UI)

Para garantizar la autonomía de despliegue de los equipos de desarrollo y el aislamiento de código, la interfaz gráfica se desacopla bajo un patrón de arquitectura de **Micro Frontends** federados mediante **Module Federation** operando sobre **Vite**.

```
                           +---------------------------------------+
                           |          PORTAL SHELL (HOST)          |
                           | - Layout Global & Navegación          |
                           | - Orquestación de Autenticación       |
                           | - Inyección de Pinia e Instancia SDK  |
                           +---------------------------------------+
                                               |
         +-------------------------------------+-------------------------------------+
         | (Carga Perezosa por Ruta / Lazy Loading con Module Federation)             |
         v                                     v                                     v
+-------------------------------+     +-------------------------------+     +-------------------------------+
|     MICRO-SPRINT-PLANNING     |     |   MICRO-RESOURCE-ALLOCATION   |     |    MICRO-FINANCIAL-CONTROL    |
| (Remote 1)                    |     | (Remote 2)                    |     | (Remote 3)                    |
| - Desglose de tareas técnicas |     | - Matriz semanal de balanceo  |     | - Histórico de costos hora    |
| - Conciliación de desvíos     |     | - Calendario de ausencias     |     | - Análisis de ROI e impacto   |
+-------------------------------+     +-------------------------------+     +-------------------------------+

```

### 5.1. Distribución de Responsabilidades del Ecosistema

1. **El Shell (Portal Contenedor Host):** Actúa como el núcleo de la aplicación. Provee el marco común (barras de navegación, menús contextuales), resuelve de forma centralizada la sesión de Keycloak, arranca el SDK de Feature Flags e inyecta la instancia raíz de Pinia hacia los remotos.
2. **Micro UI de Planificación (`micro-sprint-planning`):** Gobierna las vistas del backlog, estimación detallada de tareas por roles y conciliación de desvíos.
3. **Micro UI de Asignación y Capacidad (`micro-resource-allocation`):** Controla los flujos visuales interactivos de arrastre de recursos, tableros de balanceo de cargas y el calendario transaccional de ausencias (`PARTY_ABSENCE`).
4. **Micro UI de Control Financiero (`micro-financial-control`):** Administrador de tarifas y proyecciones presupuestarias. Su descarga a través de la red se encuentra condicionada por el SDK; si el usuario no tiene la bandera activa, el Shell bloquea preventivamente la carga del fragmento de código JavaScript.

### 5.2. Gobernanza de Estado y Configuración Técnica de Federación

Para mitigar la duplicación de dependencias en la descarga de red y optimizar la velocidad de carga, las librerías transversales se configuran bajo la directiva de recursos compartidos (`shared`).

#### Configuración del Micro UI Proveedor (`micro-sprint-planning/vite.config.js`):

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
      exposes: {
        // Se expone la vista de planificación como un componente autónomo
        './SprintPlanningPage': './src/views/SprintPlanningPage.vue',
      },
      shared: ['vue', 'pinia', 'vue-router'] // Evita empaquetar librerías core duplicadas
    })
  ]
});

```

#### Configuración del Portal Shell Consumidor (`portal-shell/vite.config.js`):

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
        // Enrutamiento unificado bajo la infraestructura del BFF para evitar problemas de CORS
        micro_sprint_planning: 'http://localhost:8080/micros/sprints/assets/remoteEntry.js',
        micro_resource_allocation: 'http://localhost:8080/micros/recursos/assets/remoteEntry.js'
      },
      shared: ['vue', 'pinia', 'vue-router']
    })
  ]
});

```

### 5.3. El Rol Unificador del BFF de Node.js en Micros UI

La introducción de micro frontends tradicionalmente complejiza las políticas de intercambio de recursos de origen cruzado (**CORS**) y la gestión de dominios. En esta arquitectura, el **BFF en Node.js** asume el rol crítico de **Reverse Proxy y Asset Server**:

* El Portal Shell solicita todos los módulos remotos apuntando al propio dominio del BFF (`/micros/*`).
* El BFF intercepta la petición y rutea internamente hacia el contenedor o bucket S3 correspondiente donde resida el artefacto compilar del Micro UI solicitado.
* Esto elimina por completo configuraciones complejas de certificados SSL múltiples para cada micro frontend, reduce la latencia de resolución DNS y unifica la auditoría de accesos bajo un único cuello de botella controlado y seguro.

## Organizacion del Codigo

La solucion la trataré como un mono repo. Los componentes principales son:

1. **portal-shell**: Es el portal que contiene la navegacion global, el manejo de keycloak, e inyecta la instancia de pinia y el sdk de feature flags a los micro frontends.
2. **micro-sprint-planning**: Es el micro frontend que contiene la vista de planificación de sprints. Se carga de forma perezosa usando Module Federation.  
3. **micro-resource-allocation**: Es el micro frontend que contiene la vista de asignacion de recursos. Se carga de forma perezosa usando Module Federation.  
4. **micro-financial-control**: Es el micro frontend que contiene la vista de control financiero. Se carga de forma perezosa usando Module Federation.  
5. **bff-api-gateway**: Es el api gateway que se encarga de orquestar las peticiones entre el portal y los micro frontends.
6. **ppm-backend**: Es el microservicio que expone la logica de negocio y se desarrolla en Python con FastAPI.

## UX/UI Design
- Login Page: reqspecs\ui-designs\login.html
- Main Framework (Sheel): reqspecs\ui-designs\main-framework.html