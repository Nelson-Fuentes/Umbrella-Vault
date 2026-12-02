---
id: RN-identidad_visual-004
tipo: regla
modulo: identidad_visual
titulo: Tipografía y licencia
estado: vigente
fuente:
  - brand/BRAND.md
  - brand/tokens/typography.css
confianza: confirmado
spec: ""
relacionados: []
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# Tipografía y licencia

## Condición
Toda vez que se necesite tipografía de marca en una interfaz o material.

## Resultado
- **Outfit** (600/700) para títulos y el wordmark "Umbrella".
- **Inter** (400–600) para cuerpo, UI y etiquetas.
- Ambas son de Google Fonts bajo licencia **SIL Open Font License 1.1 (OFL)**: libres de uso comercial y personal, sin regalías, embebibles en web/apps, modificables y redistribuibles. La OFL solo prohíbe vender la fuente suelta bajo su propio nombre; no aplica aquí. No requieren atribución para el uso normal en el producto.
- Importar vía `brand/tokens/typography.css` (CDN de Google Fonts) o auto-hospedar descargando desde fonts.google.com (incluye el archivo de licencia OFL).
- El wordmark "Umbrella" se renderiza siempre como texto vivo, nunca como imagen rasterizada.

## Excepciones
Ninguna.

## Dónde se aplica
Cualquier interfaz del sistema.
