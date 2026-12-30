---
name: figma-to-astro
description: Traduce capturas de referencia de Figma en páginas y secciones modulares de Astro + Tailwind CSS v4 usando assets reales, respetando los tokens y reglas de AGENTS.md.
---

# Figma to Astro (Workflow Visual Responsive)
Usá esta skill cuando el usuario te pida maquetar o actualizar una ruta/sección tomando como referencia visual capturas de Figma y conectando assets locales reales.

## 1. Lectura obligatoria antes de escribir código
1. **Reglas del proyecto:** Leé `AGENTS.md`, `src/styles/global.css` (tokens en `@theme`) y `src/data/siteConfig.ts`.
   - **Regla de prioridad:** Si una captura de Figma contiene elementos desactualizados que contradicen `AGENTS.md` (por ejemplo, enlaces de navegación viejos o textos descartados), siempre manda `AGENTS.md`.
2. **Referencias visuales:** Inspeccioná visualmente todas las capturas dentro de `docs/figma-refs/<ruta>/` (o la carpeta que indique el usuario), comparando siempre la vista Desktop y la vista Mobile.
3. **Inventario de assets:** Listá los archivos en `src/assets/images/<seccion>/` (organizados por ruta o producto), `src/assets/images/global/` para fondos compartidos y `public/svg/` para SVGs animados.
   - Si solo estás moviendo archivos o corrigiendo imports rotos, no abras visualmente las imágenes; trabajá únicamente con las rutas y nombres de archivo.

## 2. Reglas estrictas de maquetación y responsive
- **Prohibido copiar píxeles fijos de Figma:** Nunca uses anchos rígidos de frame (`w-[1728px]`, `w-[1440px]`) ni `position: absolute` que rompan el flujo en pantallas intermedias. Trabajá siempre Mobile-First con Flexbox, CSS Grid y contenedores fluidos (`w-full max-w-7xl mx-auto px-4 md:px-8`).
- **Imágenes responsive con `<Image />` de `astro:assets` (Enfoque de imagen única):**
  - Trabajá por defecto con **una única imagen fuente en alta calidad** por recurso y dejá que `<Image />` genere las variantes livianas configurando `widths`, `sizes`, `object-cover`/`object-contain` y `alt` descriptivos.
  - Solo renderizá variantes separadas (`md:hidden` / `hidden md:block`) si existe explícitamente una versión alternativa por encuadre (*art direction*) en la carpeta de assets.
  - Usá `loading="eager"` y `fetchpriority="high"` únicamente en el Hero/LCP y logo superior; usá `loading="lazy"` y `decoding="async"` en el resto.
- **SVGs animados e íconos simples:**
  - Nunca pases un SVG animado por `<Image />` (pierde la animación). Servilo desde `public/svg/` con `<img>` o inline.
  - Para flechas, chevrons e íconos simples de UI, usá SVG inline limpio en lugar de pedir archivos externos.
- **Cero alucinación de assets o textos:**
  - Cargá los textos reales visibles en las capturas de Figma.
  - Si falta alguna foto, dato técnico o funcionalidad solicitada para después, no los inventes: dejá un contenedor limpio con la proporción correcta y un comentario `<!-- TODO: ... -->`.
- **Tailwind v4 puro, escalabilidad y limpieza:**
  - Resolvé el 99% de los estilos con **clases canónicas de Tailwind v4** y tokens definidos en `@theme` (cero valores hexadecimales arbitrarios salvo que no exista el token).
  - **Evitá escribir CSS custom** en `src/styles/global.css` o bloques `<style>` (salvo tokens `@theme`, `@keyframes` puntuales o `prefers-reduced-motion`).
  - Construí componentes `.astro` modulares, reutilizables y escalables (`< 250` líneas por archivo), un único `<h1>` por página y animaciones livianas (CSS + `IntersectionObserver`) que respeten `prefers-reduced-motion` y nunca oculten el Hero en `opacity: 0`.

## 3. Verificación y reporte final obligatorio
Al terminar cada ruta o sección:
1. Ejecutá `npx astro check` y `npm run build` confirmando **0 errores y 0 warnings**.
2. Entregá un resumen breve con:
   - Qué archivos de `desktop/` y `mobile/` conectaste en cada bloque.
   - Qué elementos quedaron marcados con `<!-- TODO -->`.
