---
id: FLU-knowledge_vault-004-aprobar-reglas
tipo: flujo
modulo: knowledge_vault
titulo: Aprobar las reglas de estructura del Vault
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/save_rules.rs
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/start_rules_chat.rs
  - Umbrella-Desktop/lib/modules/knowledge_vault/infrastructure/views/rules_editor.dart
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-003-reconocer-estructura]]", "[[FLU-knowledge_vault-006-alimentar]]"]
depende_de: []
actualizado: 2026-12-07
revisado: false
---

# Aprobar las reglas de estructura del Vault

El editor abre las reglas existentes o muestra las de SDD Umbrella cuando faltan. Un borrador sigue pendiente hasta que el usuario lo aprueba. Las reglas propias aprobadas tienen prioridad en caso de contradicción.

Al definir las reglas en el chat, el agente declara `campo_estado`, `valor_pendiente` y `valor_aprobado` en el frontmatter del archivo de reglas. Consulta [[FLU-knowledge_vault-007-aprobar-notas]] para la resolución que aplica el Vault.

La ayuda abre una sesión de chat con el agente y modelo elegidos. El usuario copia la propuesta al editor y la aprueba para guardarla dentro del Vault. Si el archivo está revisado se exige una confirmación específica. Si cambió desde que se abrió el editor, hay que volver a leerlo antes de guardar.
