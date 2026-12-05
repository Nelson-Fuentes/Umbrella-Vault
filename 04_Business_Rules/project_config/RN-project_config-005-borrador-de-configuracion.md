---
id: RN-project_config-005
tipo: regla
modulo: project_config
titulo: Borrador de configuración
estado: vigente
fuente:
  - Umbrella-Desktop/lib/modules/project_config/application/services/project_config_controller.dart#ProjectConfigController
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[MOD-project_config]]", "[[RN-project_config-004-guardado-concurrente]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Borrador de configuración

Los cambios de Vault, submódulos y workflow se mantienen en un borrador en memoria. **Guardar cambios** envía el documento completo en una sola operación. Queda deshabilitado si el borrador no tiene cambios, el workflow es inválido o la herramienta está desactualizada.
