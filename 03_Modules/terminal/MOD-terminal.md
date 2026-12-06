---
id: MOD-terminal
tipo: modulo
modulo: terminal
titulo: Terminal interactiva
estado: vigente
fuente:
  - Umbrella-Core/src/modules/terminal/application/mod.rs#TerminalService
  - Umbrella-Desktop/lib/modules/terminal/infrastructure/views/terminal_panel.dart#TerminalPanel
confianza: extraido
spec: "specs/004-agent-chat/spec.md"
relacionados: ["[[RN-terminal-001-pegado]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Terminal interactiva

Cada pestaña usa una PTY independiente con el clon del proyecto como directorio de trabajo. Cambiar al panel de uso conserva las pestañas. Desde Desktop, la persona puede copiar la salida de la pestaña al borrador del chat como bloque de texto.

- [[IDX-Business_Rules-terminal]] — Condiciones del pegado interactivo.
