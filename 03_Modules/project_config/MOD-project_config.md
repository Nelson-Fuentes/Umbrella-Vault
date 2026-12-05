---
id: MOD-project_config
tipo: modulo
modulo: project_config
titulo: Configuración del proyecto
estado: vigente
fuente:
  - Umbrella-Core/src/modules/project_config/mod.rs
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[ENT-project_config-001-proyecto-conocido]]", "[[ENT-project_config-002-configuracion-del-proyecto]]", "[[RN-project_config-001-compatibilidad-del-esquema]]", "[[RN-project_config-002-submodulos-directos]]", "[[RN-project_config-003-estados-del-workflow]]", "[[FLU-project_config-001-vinculacion-de-repositorios]]", "[[RN-project_config-004-guardado-concurrente]]", "[[RN-project_config-005-borrador-de-configuracion]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Configuración del proyecto

Gestiona el repositorio de especificaciones activo, su Vault opcional, los submódulos reconocidos y el workflow. Usa la sesión pública de autenticación para acceder a GitHub y conserva el registro de proyectos conocidos en SQLite local.

La sesión OAuth integrada solicita `read:user user:email project read:org repo`. Si GitHub devuelve un 404 y confirma que falta el permiso `repo`, la aplicación indica que se debe volver a iniciar sesión. La escritura también requiere acceso de escritura al repositorio.

- [[IDX-Business_Rules-project_config]]

- [[ENT-project_config-001-proyecto-conocido]] — Proyecto Umbrella conocido.
- [[ENT-project_config-002-configuracion-del-proyecto]] — Configuración del proyecto.
- [[RN-project_config-001-compatibilidad-del-esquema]] — Compatibilidad del esquema.
- [[RN-project_config-002-submodulos-directos]] — Reconocimiento de submódulos directos.
- [[RN-project_config-003-estados-del-workflow]] — Estados del workflow.
- [[FLU-project_config-001-vinculacion-de-repositorios]] — Vinculación de repositorios.
- [[RN-project_config-004-guardado-concurrente]] — Guardado concurrente.
- [[RN-project_config-005-borrador-de-configuracion]] — Borrador de configuración.
