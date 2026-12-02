---
id: RN-gestion_proyectos-007
tipo: regla
modulo: gestion_proyectos
titulo: El título de un proyecto nuevo debe ser único por propietario
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/infrastructure/adapters/github_projects_adapter.rs#create
  - Umbrella-Core/src/modules/workspace/application/usecases/create_project.rs
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]]", "[[ENT-gestion_proyectos-002-proyecto-github]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# El título de un proyecto nuevo debe ser único por propietario

## Condición
El usuario crea un GitHub Project nuevo con un título y un propietario (usuario u organización).

## Resultado
Antes de crear nada en GitHub, Umbrella compara el título contra los proyectos del mismo propietario. La comparación ignora espacios al inicio y al final y mayúsculas. Si coincide, responde `TituloDuplicado` y no crea el proyecto.

## Excepciones
- Ninguna en el código actual.

## Dónde se aplica
- Crear proyecto nuevo.

## Supuestos
- Ninguna.
