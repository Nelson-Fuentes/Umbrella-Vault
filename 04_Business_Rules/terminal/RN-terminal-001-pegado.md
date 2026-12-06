---
id: RN-terminal-001
tipo: regla
modulo: terminal
titulo: Pegado interactivo
estado: vigente
fuente:
  - Umbrella-Core/src/modules/terminal/application/usecases/paste_command.rs
  - Umbrella-Desktop/lib/modules/terminal/infrastructure/views/terminal_panel.dart#TerminalPanel
confianza: extraido
spec: "specs/004-agent-chat/spec.md"
relacionados: ["[[MOD-terminal]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Pegado interactivo

«Ejecutar en terminal» pega el comando en la pestaña y lo ejecuta: el clic es la confirmación. El pegado elimina saltos finales y caracteres de control; los tabuladores se conservan con bracketed paste y sin él pasan a ser espacios. El texto multilínea requiere confirmación y bracketed paste activo.

En un shell POSIX en espera se limpia la línea antes de pegar. Si no se puede garantizar que esté limpia, se pide confirmación. Excepción conocida: un programa interactivo en primer plano que use bracketed paste puede recibir el comando sin confirmación.
