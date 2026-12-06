---
id: RN-agent_chat-001
tipo: regla
modulo: agent_chat
titulo: Selección de skills
estado: vigente
fuente:
  - Umbrella-Core/src/modules/agent_chat/infrastructure/skills/scanner.rs#SkillScanner
  - Umbrella-Core/src/modules/agent_chat/application/usecases/list_skills.rs#ChatService
confianza: extraido
spec: "specs/004-agent-chat/spec.md"
relacionados: ["[[MOD-agent_chat]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Selección de skills

El comando / abre un catálogo de solo lectura. En caso de duplicados, tiene prioridad la skill del proyecto y luego la del agente activo. Si la skill elegida pertenece a otro agente, el chat añade al prompt las instrucciones y la ruta. El explorador omite enlaces simbólicos en las rutas que examina.
