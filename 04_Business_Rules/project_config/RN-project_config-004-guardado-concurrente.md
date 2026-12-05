---
id: RN-project_config-004-guardado-concurrente
tipo: regla
modulo: project_config
titulo: Guardado concurrente
estado: vigente
fuente:
  - Umbrella-Core/src/modules/project_config/application/usecases/save_configuration.rs
  - Umbrella-Core/src/modules/project_config/infrastructure/adapters/github_remote_repository_adapter.rs#write_configuration
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[MOD-project_config]]", "[[RN-project_config-005-borrador-de-configuracion]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Guardado concurrente

Si GitHub devuelve HTTP 409 al guardar, Umbrella vuelve a leer el SHA vigente y reintenta con el documento de la operación original. Se conserva el último guardado exitoso. Cada reintento comprueba la compatibilidad del esquema antes de escribir.
