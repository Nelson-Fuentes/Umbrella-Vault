---
id: ENT-gestion_proyectos-003
tipo: entidad
modulo: gestion_proyectos
titulo: Registro interno de proyectos agregados
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/domain/entities/umbrella_project_record.rs
  - Umbrella-Core/src/modules/workspace/infrastructure/datasources/sqlite_registry_datasource.rs#apply
  - Umbrella-Core/src/bootstrap.rs
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-002-proyecto-github]]", "[[RN-gestion_proyectos-005-registro-interno-define-agregado]]", "[[RN-gestion_proyectos-006-quitar-solo-registro-local]]", "[[RN-gestion_proyectos-008-ultima-escritura-gana]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Registro interno de proyectos agregados

## Descripción
Registro local que Umbrella guarda en SQLite (`projects_registry.sqlite3`, en el directorio de datos de la aplicación) para saber qué GitHub Projects están agregados. Es la única fuente que decide si un proyecto está `Agregado`.

## Campos clave
- `project_node_id`: clave primaria; igual al `node_id` de GitHub.
- `last_operation`: `agregar` | `quitar`. Última operación aplicada con éxito.
- `added_at` y `updated_at`: momento de la última operación de agregar y de la última escritura.
- Copia de datos del proyecto (`title`, `owner`, `project_number`, `visibility`, `html_url`, `description`, `last_activity`) para mostrarlo sin depender de GitHub.

## Estados / Ciclo de vida
- Sin fila: el proyecto es `PendienteDeAgregar`.
- Fila con `last_operation = agregar`: `Agregado`.
- Fila con `last_operation = quitar`: `PendienteDeAgregar`. La fila no se borra; conserva `added_at` para reconocer un reagregado.

## Validaciones
- Cada escritura se hace en una transacción que lee primero el `last_operation` vigente ([[RN-gestion_proyectos-008-ultima-escritura-gana]]).
- La escritura no toca GitHub ([[RN-gestion_proyectos-006-quitar-solo-registro-local]]).

## Supuestos
- Ninguna. Esquema y comportamiento salen del código citado.
