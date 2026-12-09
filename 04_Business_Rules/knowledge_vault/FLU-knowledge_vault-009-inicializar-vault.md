---
id: FLU-knowledge_vault-009-inicializar-vault
tipo: flujo
modulo: knowledge_vault
titulo: Inicializar un Vault nuevo
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/apply_template.rs#execute
  - Umbrella-Core/src/modules/knowledge_vault/mod.rs#link_new_vault
  - Umbrella-Core/src/modules/knowledge_vault/mod.rs#link_new_repository_vault
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-002-vincular-mismo-repositorio]]"]
actualizado: 2026-12-09
revisado: false
---

# Inicializar un Vault nuevo

Al crear un Vault en una carpeta vacía del repositorio de especificaciones, el usuario elige entre copiar el contenido de la plantilla pública de Karpathy o iniciar con la configuración mínima de Obsidian. La configuración compartida registra el origen como `new_template` o `new_empty`.

La descarga se prepara antes de vincular el Vault. Ante una plantilla no disponible, el usuario puede reintentar o continuar con un Vault vacío. Al vincular un Vault existente se conserva su contenido.

La inicialización también admite un repositorio recién creado en GitHub, que se crea con un README inicial y se agrega como submódulo, pudiendo aplicarse la plantilla de Karpathy. En ese caso conserva los metadatos Git y admite el README inicial del repositorio. Si falla la inicialización o el guardado de la configuración, se revierte el alta del submódulo. La creación de un Vault dentro del repositorio de especificaciones requiere una carpeta vacía.

Las opciones disponibles para ubicar el Vault son: un repositorio existente (mediante un listado buscable de repositorios), un submódulo existente, un repositorio nuevo en GitHub agregado como submódulo, o una carpeta dentro del propio repositorio de especificaciones.
