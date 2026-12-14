# PHS/BPAL Compliance Platform — Backend

Plataforma orientada a la digitalización y centralización de procesos relacionados con el **Programa de Higiene y Saneamiento (PHS)** y las **Buenas Prácticas de Almacenamiento (BPAL)**.

El backend proporciona servicios REST para gestionar operaciones de inventario, trazabilidad de productos, controles de calidad y procesos de cumplimiento, manteniendo la integridad y el aislamiento de los datos de cada organización.

> **Nota:** Este repositorio contiene documentación técnica de carácter demostrativo. El código fuente de la implementación original no se encuentra publicado.

## Objetivos del proyecto

- Digitalizar procesos operativos y registros relacionados con PHS y BPAL.
- Centralizar la información de productos, lotes, proveedores y almacenes.
- Garantizar la trazabilidad de las operaciones de inventario.
- Gestionar inspecciones, controles de calidad y liberaciones de productos.
- Registrar y dar seguimiento a no conformidades y acciones correctivas.
- Proteger la información mediante aislamiento multi-tenant y controles de acceso.

## Arquitectura

El backend utiliza una arquitectura **Modular Monolith**, organizada por responsabilidades para facilitar el mantenimiento, la evolución y la separación de los dominios funcionales.

```mermaid
flowchart TD
    A[Cliente / Frontend] --> B[REST API - Go]
    B --> C[Middleware de autenticación]
    C --> D[Handlers]
    D --> E[Services]
    E --> F[Repositories]
    F --> G[SQL / sqlc / pgx]
    G --> H[(PostgreSQL)]
    H --> I[Row Level Security - RLS]
```

### Flujo de procesamiento

1. El cliente realiza una solicitud HTTP.
2. El middleware valida la autenticación y obtiene el contexto del usuario y la organización.
3. El handler recibe y valida la solicitud.
4. La capa de servicios aplica las reglas de negocio.
5. El repositorio ejecuta las operaciones de persistencia.
6. PostgreSQL aplica las restricciones, transacciones y políticas de seguridad correspondientes.

## Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Go (Golang) | Desarrollo del backend |
| PostgreSQL | Base de datos relacional |
| SQL | Consultas y operaciones de persistencia |
| pgx/v5 | Conectividad con PostgreSQL |
| sqlc | Generación de código tipado para acceso a datos |
| JWT | Autenticación basada en tokens |
| REST API | Comunicación mediante HTTP |
| Git | Control de versiones |

## Módulos funcionales

### 1. Gestión de inventario

- Recepción de productos.
- Salidas de inventario.
- Transferencias entre almacenes.
- Ajustes de inventario.
- Consulta de existencias.
- Registro y consulta de movimientos (Kardex).

### 2. Control de productos y calidad

- Inspecciones de productos.
- Controles de peso y hermeticidad.
- Liberación de productos.
- Relación entre productos, lotes y operaciones de recepción.

### 3. Gestión de cumplimiento

- Registro y consulta de no conformidades.
- Registro de acciones inmediatas.
- Gestión de acciones correctivas.
- Seguimiento de estados y transiciones del ciclo de vida.
- Verificación de acciones correctivas y cierre de no conformidades.

### 4. Datos maestros y referencias

- Gestión de productos.
- Presentaciones de productos.
- Lotes.
- Almacenes.
- Proveedores.
- Consultas de datos para selectores y referencias funcionales.

## Seguridad e integridad de datos

La solución incorpora mecanismos orientados a proteger la información y mantener la consistencia de las operaciones.

**Aislamiento multi-tenant**
- Separación de información por organización.
- Row Level Security (RLS) en PostgreSQL.
- Contexto de organización obtenido desde la autenticación.
- Validaciones de relaciones dentro del mismo tenant.

**Control de acceso**
- Autenticación mediante JWT.
- Autorización basada en roles y permisos.
- Validación de operaciones según las capacidades del usuario.

**Integridad transaccional**
- Uso de transacciones para operaciones relacionadas.
- Restricciones y claves foráneas tenant-safe.
- Bloqueos para proteger operaciones concurrentes de inventario.
- Orden determinista de adquisición de bloqueos.
- Validación de consistencia antes de confirmar transacciones.

**Idempotencia**
- Protección de operaciones de creación frente a solicitudes repetidas.
- Uso de claves de idempotencia.
- Comparación de solicitudes mediante fingerprints SHA-256.
- Prevención de registros duplicados ante reintentos.

**Contratos de API**
- DTOs explícitos para las respuestas HTTP.
- Referencias públicas para identificar recursos.
- Separación entre identificadores internos de base de datos y datos expuestos al cliente.
- Paginación y filtros para consultas.

## Pruebas y validación

El desarrollo contempla pruebas unitarias y de integración orientadas a validar:

- Reglas de negocio.
- Integridad referencial.
- Aislamiento entre organizaciones.
- Políticas RLS y privilegios de ejecución.
- Idempotencia y solicitudes concurrentes.
- Consistencia transaccional.
- Consultas paginadas y lecturas coherentes.
- Comportamiento de las migraciones de base de datos.

Comandos de validación utilizados:

```bash
go test ./...
go vet ./...
```

## Buenas prácticas aplicadas

- Separación de responsabilidades por capas.
- Consultas SQL tipadas.
- Migraciones de base de datos versionadas.
- Validación de datos en las capas correspondientes.
- Transacciones para operaciones críticas.
- Control de concurrencia.
- Seguridad por organización.
- Pruebas automatizadas de integración.
- Diseño de contratos HTTP explícitos.

## Alcance del proyecto

El trabajo descrito corresponde a funcionalidades implementadas en el backend dentro del alcance de V1.

La plataforma tiene una visión funcional más amplia que contempla otros procesos de PHS y BPAL, cuya digitalización puede desarrollarse en fases posteriores.

## Participación técnica

Desarrollo backend, diseño de operaciones REST, persistencia de datos, implementación de reglas de negocio, seguridad multi-tenant, integridad transaccional y pruebas de integración.

## Confidencialidad

Este documento tiene fines de presentación técnica y portafolio. No incluye código fuente, credenciales, información de clientes, datos operativos ni detalles internos de infraestructura.

La publicación de este material debe contar con la autorización correspondiente de los propietarios del proyecto.
