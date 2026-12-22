# Inspección Diaria de Vehículos – PostgreSQL

## Información General

| Campo | Valor |
|---------|---------|
| Nombre de la Solución | Inspección Diaria de Vehículos |
| Código del Formulario | SDG-SST-R-16 |
| Plataforma de Automatización | n8n |
| Motor de Base de Datos | PostgreSQL |
| Esquema de Base de Datos | inspeccion |
| Tipo de Solución | Aplicación Web + Automatización |
| Estado | Solución operativa. La revisión de seguridad se entrega para pruebas controladas. |
| Área Responsable | OIN-SST |
| Tipo de Usuarios | Colaboradores con auxilio de rodamiento que no tienen acceso a Datarutas |

---

# Objetivo

Implementar una nueva herramienta para la captura digital de la Inspección Diaria de Vehículos, sustituyendo el formulario actualmente administrado mediante Microsoft Forms.

La iniciativa surge debido al volumen de información que se registra diariamente durante la ejecución de las inspecciones vehiculares. La solución utilizada actualmente presenta novedades asociadas a la sincronización, disponibilidad y consolidación de la información requerida para la generación de reportes operativos, seguimiento de cumplimiento y consultas históricas, afectando la oportunidad y confiabilidad de los datos utilizados por las áreas responsables.

Con la implementación de una solución basada en n8n y PostgreSQL se centraliza la captura, validación, almacenamiento y consulta de la información en una arquitectura transaccional diseñada para soportar un mayor volumen de registros y facilitar la administración de los datos.

La solución permite:

- Mejorar la disponibilidad y consistencia de la información registrada.
- Reducir las novedades asociadas a la sincronización y consolidación de datos.
- Garantizar la trazabilidad de colaboradores, vehículos e inspecciones realizadas.
- Disponer de información estructurada para consultas operativas y análisis posteriores.
- Facilitar la generación de reportes a partir de una base de datos centralizada.
- Optimizar los tiempos de consulta y recuperación de información histórica.
- Disminuir errores de digitación mediante mecanismos de autocompletado para colaboradores previamente registrados.
- Mantener la integridad de la información mediante validaciones y restricciones implementadas a nivel de base de datos.

---

# Alcance

La solución permite:

- Consulta automática de colaboradores registrados mediante número de identificación.
- Precarga automática de información de colaboradores previamente registrados.
- Registro y actualización de información de vehículos.
- Registro de inspecciones diarias de vehículos.
- Validación de información obligatoria antes del almacenamiento.
- Persistencia transaccional en PostgreSQL.
- Consulta histórica de inspecciones registradas.
- Integración entre formulario web y base de datos PostgreSQL.

La solución está dirigida a colaboradores con auxilio de rodamiento que actualmente deben realizar la Inspección Diaria de Vehículos y que no cuentan con acceso a la plataforma Datarutas.

---

# Arquitectura General

```mermaid
flowchart LR

A[Colaborador]
--> B[Formulario Web]

B
--> C[n8n]

C
--> D[(PostgreSQL)]

D
--> C

C
--> E[Respuesta al Usuario]
```

---


# Arquitectura del Workflow n8n

```mermaid
flowchart TD
    GET["Webhook mostrar formulario"] --> HTML["Construir interfaz HTML"] --> SHOW["Mostrar formulario"]
    POST["Webhook consultar y guardar"] --> PREP["Preparar solicitud PostgreSQL"] --> VALID{"¿Solicitud válida?"}
    VALID -->|No| API["Responder API"]
    VALID -->|Sí| USER{"¿Es consulta de usuario?"}
    USER -->|Sí| LOOK["Consultar usuario en PostgreSQL"] --> FL["Formatear consulta PostgreSQL"] --> API
    USER -->|No| CAT{"¿Es consulta de catálogos?"}
    CAT -->|Sí| LIST["Consultar catálogos PostgreSQL"] --> FC["Formatear catálogos PostgreSQL"] --> API
    CAT -->|No| SAVE["Guardar inspección en PostgreSQL"] --> FS["Formatear guardado PostgreSQL"] --> API
    PREP & HTML & LOOK & LIST & SAVE & FL & FC & FS -.-> ERR["Responder error controlado"] --> API
```

---

# Componentes de la Solución

## Workflow n8n

### Webhook mostrar formulario

Función:

- Publicar el formulario web.
- Permitir el acceso de los colaboradores al proceso de inspección diaria de vehículos.

Método:

```http
GET
```

Ruta:

```text
/inspeccion-diaria-vehiculos
```

---

### Webhook consultar y guardar

Función:

- Recibir solicitudes del formulario.
- Procesar consultas de colaboradores.
- Registrar información en PostgreSQL.

Método:

```http
POST
```

Ruta:

```text
/inspeccion-diaria-vehiculos-api
```

---

### Preparar solicitud PostgreSQL

Función:

- Validar que la solicitud sea un objeto JSON y que la acción esté permitida.
- Verificar la presencia de campos obligatorios.
- Estandarizar formatos de texto.
- Preparar el objeto JSON consumido por las consultas PostgreSQL.
- Determinar si la operación corresponde a:
  - Carga de catálogos activos mediante `catalogs`.
  - Consulta de colaborador mediante `lookup`.
  - Registro o actualización de inspección mediante `submit`.

---

### Consultar usuario en PostgreSQL

Función:

- Buscar colaboradores previamente registrados.
- Recuperar información maestra asociada al número de identificación.

Información recuperada:

- Número de identificación.
- Nombre completo.
- SPT.
- Cargo.

Propósito:

- Autocompletar el formulario.
- Evitar reprocesamiento de información existente.

---

### Guardar inspección en PostgreSQL

Función:

- Registrar vehículos.
- Registrar colaboradores.
- Registrar inspecciones.
- Actualizar información existente.
- Administrar control de duplicados.
- Mantener integridad referencial.

---

### Responder API

Función:

- Entregar respuesta JSON al formulario.
- Confirmar registros exitosos.
- Entregar información encontrada para autocompletar.
- Devolver el código HTTP calculado y la referencia de ejecución en errores controlados.

## Inventario de nodos

| Cambio | Nodos |
| --- | --- |
| Agregados | ¿Es consulta de catálogos?, Consultar catálogos PostgreSQL, Formatear catálogos PostgreSQL, Responder error controlado |
| Modificados | Construir interfaz HTML, Preparar solicitud PostgreSQL, Consultar usuario en PostgreSQL, Guardar inspección en PostgreSQL, Formatear consulta PostgreSQL, Formatear guardado PostgreSQL, ¿Es consulta de usuario?, Responder API |
| Eliminados | Ninguno |

---

# Diagrama Entidad Relación

```mermaid
erDiagram

SPT ||--o{ RECOGEDORES : pertenece

CARGO ||--o{ RECOGEDORES : ocupa

TIPO_VEHICULO ||--o{ VEHICULO : clasifica

VEHICULO ||--o{ INSPECCION_DIARIA : registra

RECOGEDORES ||--o{ INSPECCION_DIARIA : realiza

SPT {
  smallint spt_id PK
  varchar codigo
  varchar nombre
}

CARGO {
  smallint cargo_id PK
  varchar nombre
}

TIPO_VEHICULO {
  smallint tipo_vehiculo_id PK
  varchar nombre
}

VEHICULO {
  bigint vehiculo_id PK
  varchar placa
  smallint tipo_vehiculo_id FK
}

RECOGEDORES {
  bigint numero_identificacion PK
  varchar nombre_completo
  smallint spt_id FK
  smallint cargo_id FK
  bigint vehiculo_id FK
}

INSPECCION_DIARIA {
  bigint inspeccion_id PK
  bigint numero_identificacion FK
  bigint vehiculo_id FK
  date fecha_inspeccion
}
```

---

# Diccionario de Datos

## Tabla: inspeccion.spt

| Campo | Tipo | Descripción |
|---------|---------|---------|
| spt_id | smallint | Identificador del SPT |
| codigo | varchar(10) | Código interno del SPT |
| nombre | varchar(80) | Nombre del SPT |
| activo | boolean | Estado activo/inactivo |

---

## Tabla: inspeccion.cargo

| Campo | Tipo | Descripción |
|---------|---------|---------|
| cargo_id | smallint | Identificador del cargo |
| nombre | varchar(100) | Nombre del cargo |
| activo | boolean | Estado activo/inactivo |

---

## Tabla: inspeccion.tipo_vehiculo

| Campo | Tipo | Descripción |
|---------|---------|---------|
| tipo_vehiculo_id | smallint | Identificador del tipo de vehículo |
| nombre | varchar(20) | Tipo de vehículo |
| activo | boolean | Estado activo/inactivo |

---

## Tabla: inspeccion.vehiculo

| Campo | Tipo | Descripción |
|---------|---------|---------|
| vehiculo_id | bigint | Identificador interno del vehículo |
| tipo_vehiculo_id | smallint | Tipo de vehículo |
| placa | varchar(10) | Placa del vehículo |
| activo | boolean | Estado activo |
| fecha_creacion | timestamptz | Fecha de creación |
| fecha_actualizacion | timestamptz | Fecha de actualización |

---

## Tabla: inspeccion.recogedores

| Campo | Tipo | Descripción |
|---------|---------|---------|
| numero_identificacion | bigint | Identificación del colaborador |
| nombre_completo | varchar(100) | Nombre completo |
| spt_id | smallint | SPT asociado |
| cargo_id | smallint | Cargo asociado |
| vehiculo_id | bigint | Último vehículo asociado |
| activo | boolean | Estado activo |
| fecha_creacion | timestamptz | Fecha de creación |
| fecha_actualizacion | timestamptz | Fecha de actualización |

---

## Tabla: inspeccion.inspeccion_diaria

| Campo | Tipo | Descripción |
|---------|---------|---------|
| inspeccion_id | bigint | Identificador de la inspección |
| numero_identificacion | bigint | Colaborador que realiza la inspección |
| vehiculo_id | bigint | Vehículo inspeccionado |
| fecha_inspeccion | date | Fecha de la inspección |
| fecha_registro | timestamptz | Fecha de registro |
| kilometraje | bigint | Kilometraje reportado |
| observaciones_generales | text | Observaciones registradas |

La tabla almacena adicionalmente todos los campos correspondientes a:

- Documentación obligatoria.
- Seguridad activa.
- Seguridad pasiva.
- Elementos de protección.
- Estado operativo del vehículo.

---

# Flujo Operativo

```mermaid
flowchart TD

A[Inicio]
--> B[Ingreso identificación]

B --> CAT[Consultar catálogos activos]
CAT --> C{Colaborador existe}

C -->|Sí| D[Autocompletar información]

C -->|No| E[Solicitar información básica]

D --> F[Diligenciar inspección]

E --> F

F --> G[Validar información]

G --> H[Registrar en PostgreSQL]

H -->|Guardado confirmado| I[Confirmación de registro]
H -->|Error controlado| J[Mostrar mensaje y referencia]
```

---

# Persistencia de Información

El registro de información se realiza mediante una consulta SQL transaccional ejecutada por el nodo:

```text
Guardar inspección PostgreSQL
```

La lógica implementa:

1. Identificación del SPT.
2. Identificación del cargo.
3. Identificación del tipo de vehículo.
4. Inserción o actualización del vehículo.
5. Inserción o actualización del colaborador.
6. Inserción o actualización de la inspección.

Una sola consulta parametrizada valida los catálogos y ejecuta las escrituras. Si alguna selección carece de una opción activa, la consulta devuelve un conflicto antes de escribir. La confirmación requiere un ID y una fecha devueltos por PostgreSQL.

---

# Relación Colaborador - Vehículo

Un vehículo puede estar asociado a distintos colaboradores a lo largo del tiempo.

La relación operativa se establece mediante los campos:

- numero_identificacion
- vehiculo_id
- fecha_inspeccion

almacenados en la tabla:

```sql
inspeccion.inspeccion_diaria
```

La tabla:

```sql
inspeccion.recogedores
```

mantiene únicamente la última asociación conocida de vehículo para facilitar procesos de consulta y autocompletado.

---

# Controles Implementados

### Validaciones

| Campo | Regla |
| --- | --- |
| Identificación | Texto obligatorio de 1 a 19 dígitos, mayor que cero y dentro del rango de BIGINT. |
| Nombre | Texto obligatorio, espacios normalizados, hasta 100 caracteres. |
| SPT y Cargo | Opciones obligatorias de PostgreSQL, existentes y activas. |
| Tipo de vehículo | Moto o Carro, existente y activo. |
| Placa | Entre 5 y 10 caracteres, en mayúsculas, con letras ASCII, dígitos o guiones. Se recortan espacios exteriores. |
| Kilometraje | Entero entre 0 y 9223372036854775807. Admite dígitos o puntos agrupados de a tres como separadores de miles. Se envía como texto y se convierte a BIGINT en SQL. |
| Observaciones | Texto opcional, hasta 2000 caracteres, con espacios, saltos de línea y tildes conservados. |
| Respuestas de inspección | Opciones conocidas, con las preguntas obligatorias según el tipo de vehículo. |

### Catálogos

El formulario solicita los catálogos al continuar desde Identificación. PostgreSQL devuelve SPT y Cargo activos, ordenados por nombre. Los desplegables muestran los nombres y el SPT conserva su etiqueta habitual construida con los datos del catálogo. El navegador envía los ID. La consulta de colaboradores precargados recupera nombre, SPT y cargo. Si el perfil contiene una opción inactiva, se habilita la edición para seleccionar una activa. Los radios Moto y Carro conservan su diseño y se habilitan según el catálogo PostgreSQL.

La selección se valida al guardar. El guardado completo ocurre en una sola sentencia parametrizada. La sentencia comprueba los catálogos antes de realizar escrituras y devuelve un resultado explícito si falta una coincidencia. Se conserva la compatibilidad con el formato anterior que enviaba etiquetas de catálogo, siempre que sigan coincidiendo con opciones activas.

### Manejo de errores

La versión base aceptaba cuerpos de forma laxa, dependía del comportamiento predeterminado de n8n ante excepciones y el formateador de guardado anunciaba éxito sin verificar un identificador persistido. La versión corregida valida el objeto y la acción, dirige las excepciones de los nodos Code y Postgres a una salida de error y hace que `Responder API` tome el estado de la respuesta preparada. El resultado de consulta distingue expresamente un perfil inexistente de una salida inesperada. Se emplea la salida de error de n8n y la opción de código de estado del nodo de respuesta. [Nodos y salidas de error](https://docs.n8n.io/build/understand-workflows/workflow-components/work-with-nodes) · [Respond to Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/)

| HTTP | Resultado |
| --- | --- |
| 200 | Catálogos o consulta correctos. Si el colaborador no está registrado, devuelve `exists: false` para iniciar el alta. Una inspección actualizada también devuelve 200. |
| 201 | Inspección diaria creada, con ID y fecha devueltos por PostgreSQL. |
| 400 | Acción, estructura o campo inválido. |
| 404 | Ruta o recurso inexistente cuando aplica. Las acciones del flujo no declaran un recurso cuya ausencia impida continuar. Un webhook sin registrar devuelve el 404 de n8n. |
| 409 | SPT, cargo o tipo de vehículo no disponible al enviar, o conflicto de integridad reconocido. |
| 500 | Excepción interna, error SQL sin clasificación funcional o respuesta de base de datos incompleta. |
| 503 | Conexión o disponibilidad de PostgreSQL, tiempo de sentencia reconocido o catálogo requerido vacío. |

Los errores controlados exponen `ok`, `code`, `category`, un mensaje en español y `execution_id`. El registro técnico preparado contiene ID de ejecución, etapa, código y estado. El flujo evita conservar datos de ejecución de forma predeterminada. La captura del registro de Code en producción depende de la configuración de n8n. La opción documentada para instalaciones propias es `CODE_ENABLE_STDOUT=true`, que debe gestionarse a nivel de instancia. [Configuración de registros de n8n](https://docs.n8n.io/hosting/configuration/environment-variables/logs/)

Se configuraron 5 segundos para conexión PostgreSQL, 20 para el cliente web y 25 para la ejecución del workflow. Los errores que ocurran antes del disparador o tras una cancelación del motor dependen de n8n y del proxy. En el entorno de prueba, verifica los límites con una consulta bloqueada y confirma con el administrador el `statement_timeout` del rol dedicado. Cancelar la espera en el navegador no cancela por sí mismo la transacción. [Ajustes del workflow](https://docs.n8n.io/workflows/settings/) · [Opciones del nodo Postgres](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.postgres/)

## Integridad Referencial

El esquema conserva las claves foráneas entre SPT, Cargo, tipo de vehículo, vehículo, recogedores e inspección diaria.

---

# Restricción de Duplicados

No se generan registros duplicados cuando:

- El mismo colaborador.
- Reporta el mismo vehículo.
- Durante la misma fecha.

En este escenario se actualiza el registro existente.

La restricción es aplicada mediante:

```sql
UNIQUE (
  numero_identificacion,
  vehiculo_id,
  fecha_inspeccion
)
```

Lo anterior garantiza un único registro diario por vehículo y colaborador.

---

# Carga Inicial de Usuarios

## Objetivo

Precargar información para autocompletar:

- Nombre completo.
- SPT.
- Cargo.

---

## Resultado

Carga inicial ejecutada sobre:

```sql
inspeccion.recogedores
```

Cantidad cargada:

```text
335 colaboradores
```

Los registros quedan disponibles para consulta automática durante el diligenciamiento del formulario.
