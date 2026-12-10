# Specs (Spec-Driven Development)

Una carpeta por issue, numerada como el issue:

| Archivo | Responde | Se cambia cuando |
|---|---|---|
| `spec.md` | Qué y por qué; criterios de aceptación | cambia el requisito |
| `plan.md` | Cómo: archivos y decisiones técnicas | cambia el enfoque |
| `tasks.md` | Pasos y verificación, con checkboxes | se avanza |

Flujo: issue → spec → plan → tasks → rama `feat/<n>-<slug>` → PR que cierra el issue.
No se implementa con preguntas abiertas que bloqueen la tarea.

| Spec | Estado |
|---|---|
| [045 Atribución Google Cloud / Gemini](045-atribucion-google-cloud/spec.md) | Fase 1 implementada, falta revisión visual; Fase 2 espera aprobación de Google |
| [046 NVIDIA Inception](046-nvidia-inception/spec.md) | Implementada, falta revisión visual y validar resguardo y tamaño |

Orden: 045 y luego 046. Ambas tocan `TechStack.astro` y `Footer.astro` (no en paralelo).
El PR #44 también toca `Footer.astro`, en otras líneas.
