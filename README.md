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
| Estado | Operativo |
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

A[Webhook mostrar formulario]

A --> B[Mostrar formulario]

C[Webhook consultar y guardar]

C --> D[Preparar solicitud PostgreSQL]

D --> E{Solicitud válida}

E -->|Consulta| F{Es consulta usuario}

F --> G[Consultar usuario PostgreSQL]

G --> H[Formatear consulta PostgreSQL]

H --> I[Responder API]

E -->|Guardar| J[Guardar inspección PostgreSQL]

J --> K[Formatear guardado PostgreSQL]

K --> I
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

- Validar la estructura mínima de la solicitud recibida.
- Verificar la presencia de campos obligatorios.
- Estandarizar formatos de texto.
- Preparar el objeto JSON consumido por las consultas PostgreSQL.
- Determinar si la operación corresponde a:
  - Consulta de colaborador.
  - Registro de inspección.

---

### Consultar usuario PostgreSQL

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

### Guardar inspección PostgreSQL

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
- Informar errores de validación cuando aplique.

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

B --> C{Colaborador existe}

C -->|Sí| D[Autocompletar información]

C -->|No| E[Solicitar información básica]

D --> F[Diligenciar inspección]

E --> F

F --> G[Validar información]

G --> H[Registrar en PostgreSQL]

H --> I[Confirmación de registro]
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

Las operaciones se ejecutan en PostgreSQL garantizando consistencia e integridad de la información.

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

## Validación de Identificación

Solo se aceptan valores numéricos para el número de identificación.

---

## Validación de Placa

La placa es validada mediante restricciones definidas en PostgreSQL que verifican:

- Conversión automática a mayúsculas.
- Longitud mínima y máxima permitida.
- Restricción de caracteres válidos.

Estas validaciones son implementadas mediante restricciones CHECK.

---

## Validación de Kilometraje

Condiciones:

- Valor numérico.
- Mayor o igual a cero.

---

## Validación de Catálogos

Las operaciones validan existencia de:

- SPT.
- Cargo.
- Tipo de vehículo.

---

## Integridad Referencial

Implementada mediante claves foráneas entre:

- spt
- cargo
- tipo_vehiculo
- vehiculo
- recogedores
- inspeccion_diaria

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

---

## Consideraciones Operativas

La carga inicial fue ejecutada una única vez durante la etapa de despliegue de la solución.

Este proceso no hace parte de la operación normal del workflow y no se ejecuta durante el registro diario de inspecciones.