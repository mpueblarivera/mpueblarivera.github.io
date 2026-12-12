# To-Do: Portafolio Profesional (`mpueblarivera.github.io`)

## 1. Inicializar el repositorio Git para GitHub Pages
- [x] Crear la carpeta `mpueblarivera.github.io` e inicializar Git (`main`).
- [x] Crear `.gitignore` base para web estática.
- [ ] Crear el repositorio remoto `mpueblarivera.github.io` en GitHub y conectarlo (`git remote add origin ...`).
- [ ] Habilitar **GitHub Pages** en *Settings → Pages* (rama `main`, carpeta `/ (root)`).

## 2. Guardar el archivo maestro `DESIGN.md`
- [ ] Crear la carpeta `.agent/` o `docs/brand/` dentro del repositorio.
- [ ] Copiar `design_system_ingenier_a_editorial.md` como `DESIGN.md`.
- [ ] Hacer commit del archivo maestro.
- [ ] **Verificación:** Confirmar que `DESIGN.md` contiene los tokens de color (HEX), familias tipográficas, reglas de espaciado y estilo de componentes.

## 3. Generar la guía de estilo visual (`styleguide.html`) con `agy` CLI
- [ ] Abrir `agy` CLI en la raíz del repositorio.
- [ ] Pedirle que lea `DESIGN.md` y genere `styleguide.html` (con Tailwind CDN o CSS puro) renderizando muestras de color, escala tipográfica, botones y tarjetas.
- [ ] **Verificación:** Abrir `styleguide.html` en el navegador local y comprobar que coincide visualmente con Stitch, versionado en Git y editable por código.

## 4. Convertir `DESIGN.md` en una skill o regla permanente para `agy` CLI
- [ ] Copiar o referenciar `DESIGN.md` en el directorio global de `agy` (`~/.gemini/config/skills/` o `~/.gemini/config/GEMINI.md`).
- [ ] Probar pidiendo a `agy` generar un componente, tema de Matplotlib o README con badges aplicando las reglas de `DESIGN.md`.
- [ ] **Verificación:** Comprobar que los códigos HEX y fuentes generados coinciden con `DESIGN.md` sin tener que repetirlos en el prompt.

## 5. Generar las pantallas reales del portafolio en Stitch
- [ ] En Stitch, seleccionar tu Design System como base.
- [ ] Generar las pantallas del portafolio: **Hero**, **Proyectos** y **Experiencia**.
- [ ] Exportar el código fuente (HTML/CSS o React) de cada pantalla.
- [ ] **Verificación:** Confirmar que tienes el código exportado listo para integrar en el repositorio junto a `DESIGN.md`.

## 6. Integrar y unificar las vistas HTML en el repositorio
- [ ] Guardar las pantallas exportadas (`index.html` para Hero, `proyectos.html`, `experiencia.html`, etc.) en el repositorio.
- [ ] Usar `agy` CLI (con `DESIGN.md` como regla permanente) para unificar estilos, navegación y enlaces entre todas las pantallas.
- [ ] Hacer `git commit` y `git push` para publicar en GitHub Pages.
- [ ] **Verificación:** Comprobar que todas las páginas cargan localmente y en GitHub Pages con coherencia visual y respetando los tokens de `DESIGN.md`.
