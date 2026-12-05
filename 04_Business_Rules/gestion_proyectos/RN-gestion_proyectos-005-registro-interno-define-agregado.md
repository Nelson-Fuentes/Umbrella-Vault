---
id: RN-gestion_proyectos-005
tipo: regla
modulo: gestion_proyectos
titulo: El registro interno, y no GitHub, decide si un proyecto está agregado
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/infrastructure/repositories/github_project_repository.rs#registered_project
  - Umbrella-Core/src/modules/workspace/infrastructure/datasources/sqlite_registry_datasource.rs#associated_projects
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[ENT-gestion_proyectos-002-proyecto-github]]"]
depende_de: []
actualizado: 2026-12-04
revisado: false
---

# El registro interno, y no GitHub, decide si un proyecto está agregado

## Condición
Al presentar o consultar el estado de un GitHub Project en el workspace.

## Resultado
Un GitHub Project es `Agregado` cuando SQLite contiene la asociación con un repositorio de especificaciones conocido. Los registros históricos sin asociación vuelven a aparecer en pendientes si el proveedor confirma el permiso de administración.

## Excepciones
- Un proyecto agregado que GitHub ya no resuelve sigue `Agregado` con `NoDisponible` ([[RN-gestion_proyectos-010-proyecto-no-disponible-sin-acciones]]).

## Dónde se aplica
- Agrupación del workspace en "Agregados" y "Pendientes de agregar".
- Transiciones de agregar, crear y quitar.

## Supuestos
- Ninguna.
