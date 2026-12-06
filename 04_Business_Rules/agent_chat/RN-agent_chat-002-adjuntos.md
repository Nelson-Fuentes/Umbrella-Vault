---
id: RN-agent_chat-002
tipo: regla
modulo: agent_chat
titulo: Adjuntos locales
estado: vigente
fuente:
  - Umbrella-Core/src/modules/agent_chat/infrastructure/attachments.rs#FileAttachments
  - Umbrella-Core/src/modules/agent_chat/application/usecases/send_message.rs#ChatService
confianza: extraido
spec: "specs/004-agent-chat/spec.md"
relacionados: ["[[MOD-agent_chat]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Adjuntos locales

El chat valida el tipo y tamaño de cada archivo elegido y guarda una copia asociada al mensaje. Si el nuevo agente no admite adjuntos del historial, pide confirmación para seguir con contexto parcial. Para enviar un archivo nuevo incompatible, la persona puede quitarlo o cambiar a un agente compatible. Al borrar la sesión se eliminan las copias administradas y se conservan los originales.
