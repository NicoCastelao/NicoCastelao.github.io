# Nico Castelao — notas de matemática

Sitio hecho con [Hugo](https://gohugo.io). Se publica solo con cada cambio en `main`.

## Publicar una nota nueva

1. Creá un archivo en `content/posts/`, por ejemplo `content/posts/el-grupo-fundamental.md`.
2. Arriba de todo va el encabezado:

   ```
   ---
   title: "El grupo fundamental"
   date: 2027-01-15
   tags: ["topología"]
   summary: "Una o dos oraciones que aparecen en la portada."
   ---
   ```

3. Debajo, el texto en Markdown:
   - fórmulas en LaTeX: `$x^2$` en línea, `$$ ... $$` en bloque;
   - notas al pie: `texto[^1]` y al final `[^1]: la nota`;
   - videos: subilos a `static/videos/` y escribí `{{</* video "/videos/carpeta/v1.mp4" */>}}`.
4. Guardá (commit). En uno o dos minutos la nota aparece en el sitio.
