---
id: FLU-knowledge_vault-006-alimentar
tipo: flujo
modulo: knowledge_vault
titulo: Preparar y retomar una alimentación del Vault
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/start_feed.rs
  - Umbrella-Desktop/lib/modules/knowledge_vault/infrastructure/views/feed_dialog.dart
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-007-aprobar-notas]]"]
depende_de: ["[[FLU-knowledge_vault-004-aprobar-reglas]]"]
actualizado: 2026-12-07
revisado: false
---

# Preparar y retomar una alimentación del Vault

El usuario elige el agente, el modelo y, si el modelo lo admite, el esfuerzo. Core comprueba la escritura, enumera las áreas Markdown versionadas y avisa de los cambios locales del Vault y de los cambios detectados en la rama remota. Si la configuración o las advertencias cambian durante la selección, el usuario revisa el alcance actualizado.

El chat recibe las reglas y la estructura confirmada. El objetivo encarga al agente trabajar por tandas, informar de lo cubierto y lo pendiente, reutilizar las notas existentes, dejarlas en borrador y presentar por separado las propuestas para notas revisadas. El historial del chat permite retomar una sesión iniciada.

El prompt indica el campo y el valor pendiente resueltos para el Vault. Con los valores predeterminados, las notas nuevas usan `status: draft` y una nota existente que solo tenga `estado` conserva esa clave. [[FLU-knowledge_vault-007-aprobar-notas]]
