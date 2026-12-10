# 045 · Tareas

- [x] T1. Línea base: `npm run build && grep -o '<script' dist/index.html | wc -l` (hoy: 9)
- [x] T2. Crear `src/data/atribucion.ts`
- [x] T3. `TechStack.astro`: frases, quitar logo, comentario (R2, R3, R4)
- [x] T4. `Plataforma.astro`: atribución ligada a ERI (R2)
- [x] T5. `Footer.astro`: frase y contraste (R2, R3, R5)
- [x] T6. Verificar (abajo)
- [ ] T7. Revisión visual en escritorio y móvil
- [ ] T8. PR que referencie #45 (sin cerrarlo: queda Fase 2)

## Verificación

```bash
for target in firebase pages; do
  DEPLOY_TARGET=$target npm run build || break
  grep -o 'Built on Google Cloud\|Built with Google Gemini' dist/index.html | sort | uniq -c
  grep -rnE 'GCP|Powered by|Built with Google Cloud AI|Nube de Google|Google Cloud Platform' dist --include='*.html' && echo FALLA
done
grep -o '<script' dist/index.html | wc -l   # igual a T1
grep -cE "#4285F4|#34A853|#FBBC05|#EA4335|#FFA000|#F57F17|#FFCA28" dist/index.html   # 0: sin logos de Google
```

Manual: buscar "GC" y "Google" a secas en el texto visible (el grep daría falsos positivos con Fonts, reCAPTCHA y Analytics).

## Fase 2 (bloqueada: aprobación escrita de Google)

- [ ] F1. Diseños escritorio y móvil, y envío al contacto de cuenta de Google Cloud
- [ ] F2. Adjuntar la aprobación al issue #45
- [ ] F3. Nuevo plan para incorporar los archivos aprobados
