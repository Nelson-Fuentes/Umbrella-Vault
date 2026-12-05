---
id: RN-project_config-003-estados-del-workflow
tipo: regla
modulo: project_config
titulo: Estados del workflow
estado: vigente
fuente:
  - Umbrella-Core/src/modules/project_config/domain/value_objects/workflow_config.rs#WorkflowConfig
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[MOD-project_config]]"]
depende_de: []
actualizado: 2026-12-03
revisado: false
---

# Estados del workflow

El workflow requiere al menos un estado. Los nombres deben ser no vacíos y únicos tras recortar espacios extremos y comparar sin distinguir mayúsculas de minúsculas. La posición en la lista define el orden.
