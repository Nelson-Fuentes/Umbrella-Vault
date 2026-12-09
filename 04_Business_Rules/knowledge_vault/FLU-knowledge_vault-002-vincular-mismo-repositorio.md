---
id: FLU-knowledge_vault-002-vincular-mismo-repositorio
tipo: flujo
modulo: knowledge_vault
titulo: Vincular el Vault en el repositorio de especificaciones
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/link_vault.rs#execute
  - Umbrella-Core/src/modules/knowledge_vault/mod.rs#filter_feed_sources
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-009-inicializar-vault]]", "[[FLU-knowledge_vault-010-quitar-vault]]"]
depende_de: ["[[ENT-project_config-002-configuracion-del-proyecto]]"]
actualizado: 2026-12-09
revisado: false
---

# Vincular el Vault en el repositorio de especificaciones

La modalidad `same_repo` registra una carpeta relativa en la configuración del proyecto activo. La ruta predeterminada es `.umbrella/.vault`; se admite la raíz (`.`) o una carpeta elegida. Cuando la URL seleccionada identifica el remoto `origin` de especificaciones, se aplica la misma modalidad sin agregar un submódulo.

Si la carpeta indicada dentro del repositorio de especificaciones no existe, se crea automáticamente; la ruta resultante debe permanecer dentro del repositorio, sin enlaces simbólicos ni `.git`. Si falla el guardado de la configuración, se eliminan únicamente las carpetas creadas durante el alta, y solo si quedan vacías.

El filtro para la alimentación excluye la carpeta del Vault. Si la ubicación es la raíz, excluye `.obsidian`, la ruta de reglas configurada y el inventario de rutas propias del Vault que recibe del llamador.
