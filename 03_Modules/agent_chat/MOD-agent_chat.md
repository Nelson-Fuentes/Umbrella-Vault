---
id: MOD-agent_chat
tipo: modulo
modulo: agent_chat
titulo: Chat con agentes instalados
estado: vigente
fuente:
  - Umbrella-Core/src/modules/agent_chat/mod.rs#ChatService
  - Umbrella-Core/src/modules/agent_chat/infrastructure/adapters/antigravity.rs#Antigravity
  - Umbrella-Core/src/modules/agent_chat/infrastructure/repositories/sqlite_chat_repository.rs#SqliteChatRepository
confianza: extraido
spec: "specs/004-agent-chat/spec.md"
relacionados: ["[[FLU-agent_chat-001-continuidad]]","[[FLU-agent_chat-002-cambios-de-sesion]]","[[RN-agent_chat-001-skills]]","[[RN-agent_chat-002-adjuntos]]"]
depende_de: []
actualizado: 2026-12-07
revisado: false
---

# Chat con agentes instalados

El directorio de trabajo es el clon de especificaciones del proyecto activo. El historial, las referencias de conversación y las lecturas de uso se guardan localmente. Los turnos se delegan en los CLIs oficiales con la sesión y los permisos del usuario. El texto viaja por stdin o por el protocolo del CLI. Codex recibe una respuesta de rechazo cuando solicita aprobación. El selector advierte que Antigravity puede modificar archivos sin pedir aprobación.

Antigravity agrupa sus modelos por nombre base y esfuerzo, convierte el uso restante en porcentaje usado y presenta acciones de archivo sin diferencias cuando solo recibe la ruta. Se comprobó un turno real de texto por stdin, el catálogo y las lecturas de uso. La reanudación de Antigravity devolvió error en las pruebas iniciales; el usuario dio después por superadas las pruebas en la app real (T001, T003 y T050), sin detalle por punto. La ventana de contexto de Antigravity se muestra como no disponible.

- [[IDX-Business_Rules-agent_chat]] — Contexto, skills, adjuntos y cambios del chat.
