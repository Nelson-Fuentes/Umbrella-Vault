---
id: FLU-agent_chat-001
tipo: flujo
modulo: agent_chat
titulo: Continuidad de una conversación
estado: vigente
fuente:
  - Umbrella-Core/src/modules/agent_chat/application/usecases/send_message.rs#ChatService
  - Umbrella-Core/src/modules/agent_chat/application/usecases/compact_session.rs#ChatService
  - Umbrella-Core/src/modules/agent_chat/application/usecases/sessions.rs#ChatService
  - Umbrella-Desktop/lib/modules/agent_chat/application/chat_controller.dart#ChatController
confianza: extraido
spec: "specs/004-agent-chat/spec.md"
relacionados: ["[[MOD-agent_chat]]"]
depende_de: []
actualizado: 2026-12-09
revisado: false
---

# Continuidad de una conversación

El historial local se filtra por proyecto. Al continuar con un mismo agente, el adaptador solicita recuperar su referencia nativa. Al cambiar de agente, el siguiente prompt incluye el contexto que el destino todavía no recibió. Al compactar, el agente crea un resumen para el siguiente turno y el usuario conserva el historial completo visible. Solo se resume el texto: las imágenes y demás adjuntos se mantienen completos y se reenvían junto al resumen hasta que un turno los entrega. El historial solo se considera entregado a un agente cuando su turno termina bien.

Las sesiones sin título ni mensajes quedan ocultas en el historial. Al crear una sesión, se purgan las sesiones vacías del mismo proyecto que tienen más de una hora de antigüedad y carecen de un turno activo.

Cuando un turno termina con una respuesta o un error en otra sesión, el historial la marca como no leída y avisa al usuario. Al borrar una sesión activa, Desktop solicita primero detener el agente. Si se borra la sesión abierta, se abre otra sesión o se crea una vacía.
