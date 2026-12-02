---
id: RN-gestion_proyectos-004
tipo: regla
modulo: gestion_proyectos
titulo: Solo se listan como candidatos los proyectos que el usuario puede administrar
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/infrastructure/adapters/github_projects_adapter.rs#list
  - Umbrella-Core/src/modules/workspace/infrastructure/datasources/github_projects_graphql_datasource.rs
  - Umbrella-Core/src/modules/workspace/infrastructure/repositories/github_project_repository.rs#list_groups
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-002-proyecto-github]]", "[[RN-gestion_proyectos-005-registro-interno-define-agregado]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Solo se listan como candidatos los proyectos que el usuario puede administrar

## Condición
Al listar los GitHub Projects del usuario autenticado, propios o de sus organizaciones, para el grupo "Pendientes de agregar" o para agregar uno.

## Resultado
Solo entran los proyectos donde GitHub indica que el usuario puede modificar el tablero (`viewerCanUpdate`). Un proyecto donde el usuario solo tiene lectura o colaboración sin permisos administrativos no aparece en ningún grupo. Al intentar agregar uno sin permiso, la operación responde `SinPermisos`.

## Excepciones
- El código usa `viewerCanUpdate` como aproximación de "permiso de administración". La spec pide administración explícita (FR-013). Ver Supuestos.

## Dónde se aplica
- Listado de grupos del workspace.
- Agregar un proyecto pendiente (`candidate`).

## Supuestos
- `viewerCanUpdate` es el indicador de permiso que la implementación toma por administración. No se verificó que coincida exactamente con el permiso de administración de GitHub; queda como pendiente de validación (ver el log de la bóveda, entrada de 2026-12-02).
