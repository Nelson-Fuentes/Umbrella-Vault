---
id: ENT-identidad_visual-001
tipo: entidad
modulo: identidad_visual
titulo: Isotipo
estado: vigente
fuente:
  - brand/BRAND.md
  - brand/logo/isotipo.svg
confianza: confirmado
spec: ""
relacionados: ["[[RN-identidad_visual-001-area-de-resguardo-y-tamano-minimo]]", "[[RN-identidad_visual-002-uso-incorrecto-del-isotipo]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# Isotipo

## Descripción
Marca gráfica de Umbrella Projects: una cúpula geométrica en dos tonos con un vástago que termina en un nodo de color. La cúpula representa la metodología/estructura; el nodo, el único punto de conexión hacia el proveedor de gestión de proyectos activo (ver [[RN-gestion_proyectos-001-agnosticismo-de-proveedor]]). La inclinación de -6° y el punto de estela tras el nodo sugieren movimiento.

## Campos clave
- `version`: cuál de las variantes (claro, oscuro, monocromo, app-icon, favicon).
- `tamano_px`: alto en píxeles en el contexto donde se usa; determina si corresponde la versión completa o la simplificada.
- `fondo`: color de fondo donde se coloca, para elegir la versión con contraste correcto.

## Versiones / Ciclo de vida
- **Claro** (`brand/logo/isotipo.svg`) — uso por defecto, sobre fondos claros (cream o blanco).
- **Oscuro** (`brand/logo/isotipo-oscuro.svg`) — sobre fondos oscuros.
- **Monocromo** (`brand/logo/isotipo-monocromo.svg`) — impresión a un color, sellos, marcas de agua.
- **Icono de app** (`brand/logo/app-icon.svg`) — tile redondeado 128×128 con fondo incluido.
- **Favicon** (`brand/logo/favicon.svg`) — 32×32, versión simplificada sin vástago.

## Validaciones
- Por debajo de 24px de alto en pantalla, usar siempre la versión simplificada (cúpula + nodo, sin vástago), nunca la versión completa escalada.
- La versión a usar depende del contraste con el fondo, no solo de si el fondo es claro u oscuro de forma nominal (ver [[RN-identidad_visual-002-uso-incorrecto-del-isotipo]]).
