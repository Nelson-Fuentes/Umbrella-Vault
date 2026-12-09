---
id: FLU-knowledge_vault-007-aprobar-notas
tipo: flujo
modulo: knowledge_vault
titulo: Aprobar notas del Vault y deshacer la última aprobación
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/approve_notes.rs
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/undo_last_approval.rs
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-006-alimentar]]", "[[FLU-agent_chat-002-cambios-de-sesion]]"]
depende_de: []
actualizado: 2026-12-07
revisado: false
---

# Aprobar notas del Vault y deshacer la última aprobación

El Vault resuelve el campo y los dos valores de las notas desde `campo_estado`, `valor_pendiente` y `valor_aprobado` del frontmatter de sus reglas. En ausencia de una declaración válida, interpreta una declaración textual y toma el primer y último valor. Si las reglas no los definen, usa `status` con `draft` y `approved`, y admite `estado` si la nota solo tiene esa clave.

La lista muestra la configuración y su origen. El usuario filtra por estado o carpeta, abre la vista previa Markdown, selecciona notas pendientes y confirma el total y el cambio de las notas revisadas. Cada aprobación reemplaza atómicamente el archivo y modifica solo el valor del campo resuelto.

El diario en memoria conserva la última aprobación de cada Vault. Deshacer restaura el contenido original si el archivo conserva el hash de aprobación y ambas versiones siguen siendo válidas con la configuración actual. La operación informa de los archivos omitidos.

Desde Cambios del chat, el Vault identifica las rutas que corresponden a borradores vigentes de su ámbito y aplica la misma operación de aprobación.
