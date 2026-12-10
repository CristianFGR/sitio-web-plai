# 045 · Plan

Rama: `feat/045-atribucion-google-cloud`. Sin dependencias nuevas.

| Archivo | Cambio |
|---|---|
| `src/data/atribucion.ts` (nuevo) | constantes `BUILT_ON` = "Built on Google Cloud" y `BUILT_WITH_GEMINI` = "Built with Google Gemini" |
| `src/components/TechStack.astro` | bajada con ambas frases; eliminar las tarjetas de Google Cloud, Firebase y Cloud Run; limpiar el comentario de cabecera |
| `src/components/Plataforma.astro` | línea de texto junto a la mención de ERI (aprox. línea 148) con `BUILT_WITH_GEMINI` |
| `src/components/Footer.astro` | reemplazar "Infraestructura en Google Cloud Platform" por `BUILT_ON`; subir contraste (`text-gray-600` sobre `plai-dark` no cumple AA: usar `text-gray-400`) |

Decisiones:
- Texto plano en elementos propios, no dentro de una frase en español.
- Las dos frases en TechStack van en elementos separados, nunca unidas con `|` o `+` (R6).
- Fase 2: sin código hasta tener la aprobación.
- Todo se resuelve en el build; no hay recursos nuevos, así que la ruta base no cambia.

Riesgo: sin la guía en PDF a mano, las reglas vienen del texto del issue.
