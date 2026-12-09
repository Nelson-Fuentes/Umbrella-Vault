---
id: FLU-knowledge_vault-008-guardar-en-git
tipo: flujo
modulo: knowledge_vault
titulo: Guardar el Vault en Git
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/commit_vault.rs
  - Umbrella-Desktop/lib/modules/knowledge_vault/infrastructure/views/commit_dialog.dart
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-001-vincular-submodulo]]"]
depende_de: []
actualizado: 2026-12-09
revisado: false
---

# Guardar el Vault en Git

El usuario confirma el mensaje, el commit y el push en la rama actual. Si el Vault es un submódulo, el commit y push del puntero en el repositorio de especificaciones requieren una confirmación adicional. Las operaciones de red aplican la autenticación por operación con el token de sesión descrita en [[FLU-knowledge_vault-001-vincular-submodulo]]. Un fallo de push se comunica y permite reintentar con el commit local.

En la confirmación del puntero, «Solo el Vault» guarda el submódulo y «Actualizar puntero» guarda ambos repositorios. Cerrar ese diálogo cancela el guardado. Si alguno de los repositorios que se van a guardar está en HEAD separado, se solicita cambiar a una rama antes de crear cualquier commit.
