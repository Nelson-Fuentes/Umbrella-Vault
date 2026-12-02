---
id: MOC_Mapa_de_Contenido
tipo: indice
actualizado: 2026-12-01
---

# Mapa de contenido — Módulos y dependencias

El proyecto Umbrella no tiene código fuente todavía (el tipo/stack del proyecto está por definir), salvo la decisión de producto que define el primer módulo. Este diagrama se completa en el primer Ingest, cuando exista código que analizar.

```mermaid
graph TD
    GP["MOD-gestion_proyectos<br/>Adaptador SDD Umbrella"]
    GHP["GitHub Projects<br/>(proveedor activo)"]
    JIRA["Jira<br/>(planeado)"]
    OWN["Sistema propio<br/>(planeado)"]
    IV["MOD-identidad_visual<br/>Isotipo, paleta, tipografía"]

    GP -->|proveedor activo| GHP
    GP -.->|futuro| JIRA
    GP -.->|futuro| OWN
    IV -.->|transversal, sin dependencia de código| GP
```
