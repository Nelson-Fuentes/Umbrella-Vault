---
id: FLU-knowledge_vault-009-inicializar-vault
tipo: flujo
modulo: knowledge_vault
titulo: Inicializar un Vault nuevo
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/apply_template.rs#execute
  - Umbrella-Core/src/modules/knowledge_vault/mod.rs#link_new_vault
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-002-vincular-mismo-repositorio]]"]
actualizado: 2026-12-07
revisado: false
---

# Inicializar un Vault nuevo

Al crear un Vault en una carpeta vacía del repositorio de especificaciones, el usuario elige entre copiar el contenido de la plantilla pública de Karpathy o iniciar con la configuración mínima de Obsidian. La configuración compartida registra el origen como `new_template` o `new_empty`.

La descarga se prepara antes de vincular el Vault. Ante una plantilla no disponible, el usuario puede reintentar o continuar con un Vault vacío. Al vincular un Vault existente se conserva su contenido.
