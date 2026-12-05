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
relacionados: ["[[ENT-project_config-001-proyecto-conocido]]", "[[ENT-gestion_proyectos-002-proyecto-github]]", "[[RN-gestion_proyectos-005-registro-interno-define-agregado]]", "[[RN-gestion_proyectos-006-quitar-solo-registro-local]]", "[[RN-gestion_proyectos-008-ultima-escritura-gana]]", "[[RN-gestion_proyectos-012-tablero-activo]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Registro interno de proyectos agregados

## Descripción
Registro en `projects_registry.sqlite3`, dentro del directorio de datos de la aplicación. La tabla `github_project_associations` relaciona el `node_id` de GitHub con el identificador de [[ENT-project_config-001-proyecto-conocido]]. La asociación determina si el GitHub Project sale de pendientes.

## Campos históricos de `umbrella_project_records`
- Clave primaria compuesta por `umbrella_project_id` (identificador del proyecto Umbrella) y `project_node_id` (el `node_id` de GitHub).
- Si no hay proyecto Umbrella activo, `umbrella_project_id` es una cadena vacía. La migración conserva los registros anteriores con ese valor.
- `last_operation`: `agregar` | `quitar`. Última operación aplicada con éxito.
- `added_at` y `updated_at`: momento de la última operación de agregar y de la última escritura.
- Copia de datos del proyecto (`title`, `owner`, `project_number`, `visibility`, `html_url`, `description`, `last_activity`) para mostrarlo sin depender de GitHub.

## Estados / Ciclo de vida
- Sin asociación, incluso si existe una fila histórica: `PendienteDeAgregar`.
- Con asociación confirmada en SQLite: `Agregado`.
- Al quitar el proyecto conocido se elimina su asociación en la misma transacción. El tablero elegible vuelve a pendientes al consultar el listado, incluso si conserva un registro histórico de `remove_project`.

## Validaciones
- Cada escritura se hace en una transacción que lee primero el `last_operation` vigente ([[RN-gestion_proyectos-008-ultima-escritura-gana]]).
- La escritura no toca GitHub ([[RN-gestion_proyectos-006-quitar-solo-registro-local]]).

## Supuestos
- Ninguna. Esquema y comportamiento salen del código citado.
