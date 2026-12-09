---
id: MOD-knowledge_vault
tipo: modulo
modulo: knowledge_vault
titulo: Base de conocimiento del proyecto
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/mod.rs#link_existing_vault
  - Umbrella-Core/src/modules/knowledge_vault/mod.rs#link_same_repo_vault
  - Umbrella-Core/src/modules/knowledge_vault/mod.rs#link_new_vault
  - Umbrella-Core/src/modules/knowledge_vault/mod.rs#save_rules
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[FLU-knowledge_vault-001-vincular-submodulo]]", "[[FLU-knowledge_vault-002-vincular-mismo-repositorio]]", "[[FLU-knowledge_vault-003-reconocer-estructura]]", "[[FLU-knowledge_vault-004-aprobar-reglas]]", "[[FLU-knowledge_vault-005-mezclar-reglas-de-agentes]]", "[[FLU-knowledge_vault-006-alimentar]]", "[[FLU-knowledge_vault-007-aprobar-notas]]", "[[FLU-knowledge_vault-008-guardar-en-git]]", "[[FLU-knowledge_vault-009-inicializar-vault]]", "[[FLU-knowledge_vault-010-quitar-vault]]"]
depende_de: ["[[ENT-project_config-002-configuracion-del-proyecto]]"]
actualizado: 2026-12-07
revisado: false
---

# Base de conocimiento del proyecto

Gestiona el vínculo opcional de un Vault con el repositorio de especificaciones activo. La ubicación se guarda en la configuración compartida del proyecto y puede apuntar a un submódulo o a una carpeta del mismo repositorio.

- [[IDX-Business_Rules-knowledge_vault]] — Vinculación, reconocimiento, reglas, alimentación, aprobación de notas y guardado en Git.
