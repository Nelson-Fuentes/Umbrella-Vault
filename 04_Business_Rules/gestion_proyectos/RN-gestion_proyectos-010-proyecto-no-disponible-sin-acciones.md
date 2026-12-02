---
id: RN-gestion_proyectos-010
tipo: regla
modulo: gestion_proyectos
titulo: Un proyecto agregado que GitHub ya no resuelve queda "No disponible" sin acciones
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/infrastructure/repositories/github_project_repository.rs#registered_project
  - Umbrella-Desktop/lib/modules/workspace/infrastructure/views/widgets/project_card.dart
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-002-proyecto-github]]", "[[RN-gestion_proyectos-005-registro-interno-define-agregado]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Un proyecto agregado que GitHub ya no resuelve queda "No disponible" sin acciones

## Condición
Un proyecto con registro `agregar` ya no se resuelve en GitHub por su `node_id`. Puede haber sido eliminado o renombrado en GitHub.

## Resultado
El proyecto sigue en el grupo "Agregados" con `availability = NoDisponible`. La tarjeta muestra la pastilla "No disponible", oculta el enlace a GitHub y no ofrece ninguna acción. El registro interno no cambia.

## Excepciones
- Si GitHub resuelve el `node_id` pero el usuario ya no puede administrar el proyecto, el proyecto se oculta de la lista en lugar de marcarse. Ver la nota de discrepancias en [[MOD-gestion_proyectos]].

## Dónde se aplica
- Grupo "Agregados" del workspace.

## Supuestos
- Ninguna.
