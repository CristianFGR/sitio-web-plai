# 046 · Plan

Rama: `feat/046-nvidia-inception`, después de fusionar 045. Sin dependencias nuevas.

| Archivo | Cambio |
|---|---|
| `public/images/nvidia-inception-member.svg` (nuevo) | SVG oficial a color, sin modificar |
| `public/images/nvidia-inception-member-mono.svg` (nuevo) | SVG oficial monocromo, sin modificar |
| `src/components/NvidiaBadge.astro` (nuevo) | imagen y texto de membresía, usado por las dos secciones |
| `src/components/TechStack.astro` | bloque propio bajo la grilla, sobre `bg-gray-50`, con el resguardo como padding |
| `src/components/Footer.astro` | versión monocroma sobre la barra inferior, 148×64 px |

Decisiones:
- No va dentro de las tarjetas de 56 px ni hereda su `opacity-60`.
- `<img>`, no SVG en línea, para no alterar el archivo.
- Dimensiones y resguardo: tomarlos de la guía antes de escribir el marcado.
