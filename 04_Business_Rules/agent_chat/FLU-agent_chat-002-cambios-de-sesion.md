---
id: FLU-agent_chat-002
tipo: flujo
modulo: agent_chat
titulo: Revisar cambios de archivos de una sesión
estado: vigente
fuente:
  - Umbrella-Core/src/modules/agent_chat/application/usecases/session_changes.rs#TurnChanges
  - Umbrella-Desktop/lib/modules/agent_chat/infrastructure/views/changes_tab.dart#ChangesTab
  - Umbrella-Desktop/lib/modules/agent_chat/infrastructure/views/diff_viewer.dart#DiffViewer
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-agent_chat]]", "[[ENT-agent_chat-001-linea-base-de-sesion]]"]
depende_de: ["[[FLU-knowledge_vault-007-aprobar-notas]]"]
actualizado: 2026-12-08
revisado: false
---

# Revisar cambios de archivos de una sesión

Al empezar cada turno, el chat toma una línea base del repositorio de especificaciones y sus submódulos disponibles. Los cambios observados durante el turno se acumulan en la sesión y actualizan el panel. Las ediciones simultáneas del agente y del usuario se registran juntas. Durante el turno los escaneos se ejecutan en segundo plano con al menos un segundo entre inicios. Al finalizar, se comprueban los cambios pendientes.

El visor muestra modificaciones, versiones alineadas o una vista previa nativa. Los archivos grandes se cargan por tramos que conservan la numeración de líneas de cada versión. La interfaz avisa cuando una vista no está disponible. La aprobación individual o en bloque consulta el estado vigente de las notas en el Vault.
