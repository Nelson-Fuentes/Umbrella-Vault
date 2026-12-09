---
id: MOC_Mapa_de_Contenido
tipo: indice
actualizado: 2026-12-07
---

# Mapa de contenido — Módulos y dependencias

```mermaid
graph TD
    GP["MOD-gestion_proyectos<br/>Adaptador SDD Umbrella"]
    GHP["GitHub Projects<br/>(proveedor activo)"]
    JIRA["Jira<br/>(planeado)"]
    OWN["Sistema propio<br/>(planeado)"]
    IV["MOD-identidad_visual<br/>Isotipo, paleta, tipografía"]
    PC["MOD-project_config<br/>Configuración del proyecto"]
    KV["MOD-knowledge_vault<br/>Base de conocimiento"]
    AUTH["API pública de autenticación"]
    REST["GitHub REST"]
    SQLITE["Registro local SQLite"]
    CHAT["MOD-agent_chat<br/>Chat con agentes instalados"]
    TERM["MOD-terminal<br/>Terminal interactiva"]
    CLIS["CLIs oficiales"]
    PTY["PTY del sistema"]

    GP -->|proveedor activo| GHP
    GP -.->|futuro| JIRA
    GP -.->|futuro| OWN
    IV -.->|transversal, sin dependencia de código| GP
    PC -->|sesión pública| AUTH
    PC -->|repositorios y configuración compartida| REST
    PC -->|alta del repositorio y asociación| SQLITE
    KV -->|ruta activa y configuración compartida| PC
    GP -->|consulta de asociaciones| SQLITE
    CHAT -->|turnos y lectura de uso| CLIS
    CHAT -->|historial local| SQLITE
    CHAT -.->|aprobación de borradores por puerto inyectado| KV
    TERM -->|pestaña interactiva| PTY
```
