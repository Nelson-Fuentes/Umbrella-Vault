---
id: ENT-agent_chat-001
tipo: entidad
modulo: agent_chat
titulo: Línea base de archivos de un turno
estado: vigente
fuente:
  - Umbrella-Core/src/modules/agent_chat/domain/session_changes.rs#SessionBaseline
  - Umbrella-Core/src/modules/agent_chat/infrastructure/repositories/sqlite_chat_repository.rs#SqliteChatRepository
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[FLU-agent_chat-002-cambios-de-sesion]]"]
depende_de: []
actualizado: 2026-12-07
revisado: false
---

# Línea base de archivos de un turno

Cada turno registra en SQLite las rutas observadas al empezar y el hash de cada versión. Las copias se guardan por hash en la carpeta de datos de la sesión. Al borrar la sesión se eliminan sus registros y sus copias.
