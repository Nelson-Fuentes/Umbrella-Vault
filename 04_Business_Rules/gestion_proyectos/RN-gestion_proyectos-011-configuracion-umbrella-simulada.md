---
id: RN-gestion_proyectos-011
tipo: regla
modulo: gestion_proyectos
titulo: La configuración de Umbrella en GitHub está simulada: no se escribe nada en GitHub
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/domain/value_objects/config_item.rs#mock_checklist
  - Umbrella-Core/src/modules/workspace/infrastructure/adapters/github_projects_adapter.rs#read_configuration
  - Umbrella-Core/src/modules/workspace/infrastructure/adapters/github_projects_adapter.rs#apply_configuration
  - Umbrella-Core/src/modules/workspace/infrastructure/repositories/github_project_repository.rs#add_project
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]]", "[[RN-gestion_proyectos-002-github-projects-proveedor-por-defecto]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# La configuración de Umbrella en GitHub está simulada: no se escribe nada en GitHub

## Condición
El usuario agrega o crea un GitHub Project, y la metodología debería aplicar su configuración (estados posteriores a Backlog, campos Estimate e Impact Score, iteración, prioridades P0 a P3 y etiquetas base).

## Resultado
Actualización 2026-12-05: se eliminó la configuración simulada y su checklist. Agregar verifica el tablero y los permisos, muestra un resumen y, tras confirmar, solo guarda el registro local; no modifica campos ni etiquetas en GitHub. Crear sí crea el tablero en GitHub y lo registra. Las fuentes `mock_checklist`, `read_configuration` y `apply_configuration` ya no existen.

## Excepciones
- La aplicación de la configuración Umbrella en GitHub no está implementada.

## Dónde se aplica
- Agregar un proyecto pendiente.
- Crear un proyecto nuevo.
- Reagregar un proyecto quitado.

## Supuestos
- La definición exacta de la configuración canónica queda fuera de alcance de la spec 002 (data-model.md, research.md §6). Se resolverá en una especificación futura.
