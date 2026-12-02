---
id: MOD-identidad_visual
tipo: modulo
modulo: identidad_visual
titulo: Identidad visual — Umbrella Projects
estado: vigente
fuente:
  - brand/BRAND.md
confianza: confirmado
spec: ""
relacionados: ["[[MOD-gestion_proyectos]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# Identidad visual — Umbrella Projects

## Responsabilidad de negocio
Define y protege la marca visual del producto (isotipo, paleta, tipografía) para que se use de forma consistente en cualquier interfaz o material, sin depender de quién la implemente. Es un módulo transversal: no ejecuta lógica de negocio, pero cualquier UI del sistema depende de sus reglas.

## Entradas / Salidas
- Entradas: ninguna (son reglas fijas, no datos de runtime).
- Salidas: tokens de color y tipografía, y restricciones de uso que cualquier interfaz debe respetar.

## Submódulos
Pendiente: aún no hay submódulos (no hay código de UI todavía).

## Dependencias
- [[IDX-Business_Rules-identidad_visual]]

## Archivos fuente (fuera del Vault)
Los assets usables en código (SVG, tokens CSS/JSON) viven en `brand/` en la raíz del repositorio, no en esta bóveda — el Vault documenta las reglas, no guarda binarios. Ver `brand/BRAND.md` como documento completo.
