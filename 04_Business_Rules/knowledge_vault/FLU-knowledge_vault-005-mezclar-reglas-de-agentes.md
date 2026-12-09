---
id: FLU-knowledge_vault-005-mezclar-reglas-de-agentes
tipo: flujo
modulo: knowledge_vault
titulo: Mezclar las reglas de los agentes
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/propose_rules_merge.rs
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/link_rule_files.rs
  - Umbrella-Desktop/lib/modules/knowledge_vault/infrastructure/views/rules_merge_dialog.dart
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]"]
depende_de: []
actualizado: 2026-12-07
revisado: false
---

# Mezclar las reglas de los agentes

El editor muestra las reglas de lectura y escritura de SDD Umbrella junto al contenido de AGENTS.md y CLAUDE.md. El usuario ajusta la propuesta a mano o con ayuda de un agente y aprueba el contenido que se guardará. Un comentario Markdown identifica una propuesta que ya se aprobó para que el usuario pueda editarla en el siguiente guardado. Si un archivo cambió desde la lectura inicial, se exige abrir una nueva propuesta.

CLAUDE.md apunta a AGENTS.md salvo que el par ya esté enlazado en sentido inverso. Un enlace a otro destino o un ciclo requiere revisión. Si el entorno impide crear el enlace, el usuario puede aprobar dos copias que Umbrella actualiza juntas al guardar. Al abrir la mezcla se avisa si el contenido difiere.
