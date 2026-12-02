---
id: RN-identidad_visual-003
tipo: regla
modulo: identidad_visual
titulo: Paleta de color y contraste mínimo
estado: vigente
fuente:
  - brand/BRAND.md
  - brand/tokens/colors.css
  - brand/tokens/colors.json
confianza: confirmado
spec: ""
relacionados: ["[[ENT-identidad_visual-001-isotipo]]", "[[RN-identidad_visual-002-uso-incorrecto-del-isotipo]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# Paleta de color y contraste mínimo

## Condición
Toda vez que se defina o verifique un color de marca en una interfaz.

## Resultado
Los únicos colores de marca válidos son los de `brand/tokens/colors.css` / `colors.json`:

| Token | Hex | Rol |
|---|---|---|
| `--umbrella-ink` | `#1A1C23` | Texto principal, vástago, versión monocromática |
| `--umbrella-primary` | `#2B3A67` | Mitad izquierda de la cúpula, fondo de icono de app |
| `--umbrella-primary-soft` | `#3D5AC0` | Mitad derecha de la cúpula |
| `--umbrella-accent` | `#FF3B5C` | Nodo conector, acentos puntuales — nunca color base |
| `--umbrella-cream` | `#F7F4EC` | Fondo claro por defecto |
| `--umbrella-cream-soft` | `#B9B3A0` | Mitad derecha de la cúpula sobre fondo oscuro |
| `--umbrella-line` | `#C9CCD6` | Bordes, separadores |
| `--umbrella-muted` | `#6B6E7A` | Texto secundario |

Cualquier combinación de texto/fondo con estos colores debe alcanzar al menos 4.5:1 de contraste (WCAG AA para texto normal). `--umbrella-ink` sobre `--umbrella-cream` o blanco, y blanco sobre `--umbrella-primary` o `--umbrella-accent`, cumplen esto por diseño.

## Excepciones
`--umbrella-muted` por debajo de 14px sobre fondos no blancos debe verificarse caso por caso: no está garantizado que cumpla 4.5:1 en esa combinación.

## Dónde se aplica
Cualquier interfaz del sistema, y [[ENT-identidad_visual-001-isotipo]].
