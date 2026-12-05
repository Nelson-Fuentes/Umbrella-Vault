---
id: RN-project_config-001-compatibilidad-del-esquema
tipo: regla
modulo: project_config
titulo: Compatibilidad del esquema
estado: vigente
fuente:
  - Umbrella-Core/src/modules/project_config/domain/entities/project_configuration.rs#ConfigurationSnapshot
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[MOD-project_config]]"]
depende_de: []
actualizado: 2026-12-03
revisado: false
---

# Compatibilidad del esquema

Una versión anterior requiere actualización y admite guardados. La versión vigente admite lectura y escritura. Si falta la configuración o está incompleta, se presenta como sin configurar. Un esquema superior deja el proyecto en solo lectura, incluso si se detecta al reintentar una escritura tras un conflicto.
