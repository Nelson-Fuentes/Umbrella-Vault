---
id: RN-gestion_proyectos-006
tipo: regla
modulo: gestion_proyectos
titulo: Quitar un proyecto solo cambia el registro local
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/application/usecases/remove_project.rs#confirm_project_removal
  - Umbrella-Core/src/modules/workspace/infrastructure/repositories/github_project_repository.rs#remove_project
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]]", "[[ENT-project_config-001-proyecto-conocido]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Quitar un proyecto solo cambia el registro local

## Condición
El usuario confirma quitar un proyecto agregado de Umbrella.

## Resultado
En «Agregados», «Quitar de Umbrella» elimina el [[ENT-project_config-001-proyecto-conocido]] y su asociación local. El repositorio de GitHub, el GitHub Project, la carpeta clonada y `.umbrella/config.json` se conservan. El tablero elegible vuelve a pendientes sin recarga manual.

La operación histórica `remove_project` del tablero marca `last_operation = quitar`. La clasificación de pendientes depende de la asociación vigente.

## Excepciones
- Si la operación falla, el proyecto permanece `Agregado` hasta que se complete.

## Dónde se aplica
- Acción "Quitar" de la tarjeta de un proyecto agregado.

## Supuestos
- Ninguna.
