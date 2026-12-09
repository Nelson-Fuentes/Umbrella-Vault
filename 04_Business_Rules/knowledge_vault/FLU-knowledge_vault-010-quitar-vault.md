---
id: FLU-knowledge_vault-010-quitar-vault
tipo: flujo
modulo: knowledge_vault
titulo: Quitar o cambiar el Vault
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/unlink_vault.rs
  - Umbrella-Desktop/lib/modules/knowledge_vault/infrastructure/views/remove_vault_dialog.dart
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-001-vincular-submodulo]]", "[[FLU-knowledge_vault-002-vincular-mismo-repositorio]]"]
actualizado: 2026-12-07
revisado: false
---

# Quitar o cambiar el Vault

La configuración muestra el Vault registrado y pide confirmar antes de quitarlo. En repositorio único se limpia el registro del Vault. Para un submódulo también se retira su entrada de `.gitmodules` y el puntero del índice de Git. Si guardar la configuración falla, se restauran ambos archivos de Git.

Se conservan el repositorio, la copia local y sus notas, incluidos los cambios pendientes. Al cambiar de Vault, la confirmación da paso al flujo de vinculación existente. Hasta completar ese flujo, el proyecto permanece sin Vault.
