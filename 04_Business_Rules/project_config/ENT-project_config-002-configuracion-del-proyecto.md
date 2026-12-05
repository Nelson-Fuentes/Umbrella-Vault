---
id: ENT-project_config-002-configuracion-del-proyecto
tipo: entidad
modulo: project_config
titulo: Configuración del proyecto
estado: vigente
fuente:
  - Umbrella-Core/src/modules/project_config/domain/entities/project_configuration.rs#ProjectConfiguration
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[MOD-project_config]]"]
depende_de: []
actualizado: 2026-12-03
revisado: false
---

# Configuración del proyecto

Cada repositorio de especificaciones comparte su configuración versionada en `.umbrella/config.json`. El documento contiene las referencias de repositorios, el Vault opcional, la lista de submódulos reconocidos, el workflow y la fecha de guardado.
