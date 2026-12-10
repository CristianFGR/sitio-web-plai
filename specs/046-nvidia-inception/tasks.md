# 046 · Tareas

- [x] T0. SVG oficial a color copiado sin modificar a `public/images/` (resguardo y tamaño mínimo: ver notas de la spec)
- [x] T1. Línea base de `<script` en `dist/index.html`
- [x] T2. Bloque del distintivo en `TechStack.astro` (R1–R5)
- [x] T3. Resolver el pie de página (R6)
- [x] T4. Verificar (abajo)
- [ ] T5. Revisión visual escritorio y móvil contra la guía de NVIDIA
- [ ] T6. PR que cierre #46

## Verificación

```bash
npm run build && grep -o 'src="/images/nvidia-inception-member.svg"' dist/index.html
DEPLOY_TARGET=pages npm run build && grep -o 'src="/sitio-web-plai/images/nvidia-inception-member.svg"' dist/index.html
grep -o 'alt="NVIDIA Inception Program Member"' dist/index.html
grep -o '<script' dist/index.html | wc -l   # igual a T1
```
