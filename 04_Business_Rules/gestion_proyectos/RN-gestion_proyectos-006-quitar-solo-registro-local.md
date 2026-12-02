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
relacionados: ["[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Quitar un proyecto solo cambia el registro local

## Condición
El usuario confirma quitar un proyecto agregado de Umbrella.

## Resultado
Umbrella marca la fila del registro interno como `last_operation = quitar`. No envía ninguna mutación al GitHub Project. El proyecto vuelve a `PendienteDeAgregar`, y el historial de issues y tareas en GitHub queda intacto.

## Excepciones
- Si la operación falla, el proyecto permanece `Agregado` hasta que se complete.

## Dónde se aplica
- Acción "Quitar" de la tarjeta de un proyecto agregado.

## Supuestos
- Ninguna.
