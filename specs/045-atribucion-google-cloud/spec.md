# 045 · Atribución oficial de Google Cloud y Google Gemini

Issue: https://github.com/CristianFGR/sitio-web-plai/issues/45 (historias de usuario y detalle normativo; no se duplican aquí).

## Alcance

**Fase 1:** atribución solo en texto plano con las frases aprobadas.
**Fase 2:** logotipos y distintivo Gemini, solo con aprobación escrita del equipo de marca de Google Cloud.

## Requisitos (Fase 1)

- R1. Frases permitidas: "Built on Google Cloud", "Built with Google Cloud", "Built with AI from Google Cloud", "Built with Google Gemini". Sin traducir.
- R2. Aparecen en Stack Tecnológico, Plataforma (ligada a ERI) y Pie de página.
- R3. No hay "GCP", "GC", "Google Cloud Platform", "Powered by", "Built with Google Cloud AI", "Nube de Google" ni "Google" a secas referido a la nube.
- R4. No se publica ningún logotipo de Google Cloud ni de Gemini.
- R5. Colores del tema, contraste AA, responsivo, sin JavaScript nuevo, funciona en `/` y `/sitio-web-plai/`.
- R6. Sin separadores "+" o "|" entre marcas ni lenguaje de alianza, certificación o respaldo.

## Estado actual en producción (incumplimientos)

| Dónde | Problema | Requisito |
|---|---|---|
| `TechStack.astro`, tarjeta "Google Cloud" | logotipo dibujado a mano, no aprobado | R4 |
| `TechStack.astro:10` | "Google Cloud Platform" | R3 |
| `Footer.astro:69` (4 páginas) | "Infraestructura en Google Cloud Platform" | R3 |

## Fase 2 (diferida)

Condición de entrada: evidencia de la aprobación escrita y diseños aprobados (escritorio y móvil) adjuntos al issue.
Reglas: Gemini solo junto a ERI, nunca junto a PLAI ni en línea con texto ni dentro del producto; resguardo ≥ 2× el ancho del ícono estrella; versión negativa sobre fondo oscuro; sin filtros ni transformaciones.

La estructura que pide el issue (historia 15) se difiere: quedan solo estas reglas. El flag de build se quitó en la revisión porque nada lo usaba (decisión del usuario).

## Decisiones (usuario)

- El texto de la política de privacidad no se toca; se revisa aparte.
- Se quitan las tarjetas de Firebase y Cloud Run (íconos de Google dibujados a mano).
- Se asume que ERI usa Gemini.

## Antes de la Fase 2

Revalidar estas reglas contra la guía oficial (se mantiene fuera del repositorio).

## Fuera de alcance

El del issue. El PDF de la guía de Google no se sube al repositorio.
