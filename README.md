# ghost-blog-dawn

Fork personalizado del tema [Dawn](https://github.com/TryGhost/Dawn) para [blog.etejeda.dev](https://blog.etejeda.dev).

## Cambios respecto al tema original

- **Posts por pagina:** 10 (original: 5)
- **Estrella en destacados:** Visible en todos los posts marcados como featured, sin importar visibilidad (original: oculta o inconsistente)
- **Boton Share:** Visible solo en posts, no en pages. Estilo propio con borde redondeado
- **Imagen de tag:** Oculta por defecto en la pagina del tag (se mantiene para metadatos/SEO). Setting custom `show_tag_feature_image` para mostrarla desde Ghost Admin
- **Paleta de colores:** Pergamino alineada con [etejeda.dev](https://etejeda.dev) en light y dark mode. Acento fijado por el tema (`#9c5e10` en light, `#e0a93b` en dark), por encima del accent color de Ghost Admin
- **Fuente:** Inter como sans-serif en lugar de Mulish, incluida en el tema igual que Lora (subset latin, pesos 400/500/600/700/800 y cursiva 400/700, woff2 + woff, de [Fontsource](https://fontsource.org/fonts/inter), licencia OFL). Mulish se conserva en el bundle como en el original, pero no se descarga mientras ningun estilo la use
- **Inter y Lora con `font-display: swap`** para evitar FOIT
- **Light mode:** Background del navbar igualado al body
- **Dark mode:** Backgrounds suavizados para lectura nocturna comoda y contraste de grises ajustado para cumplir WCAG AA
- **Theme toggle manual:** Boton sol/luna en el header con persistencia entre navegacion (se resetea al recargar la pagina). Override del `prefers-color-scheme` del SO
- **Setting custom `show_reading_time`:** Permite ocultar el tiempo de lectura desde Ghost Admin
- **Lazy loading** en imagenes del carrusel de featured posts
- **JSON-LD BlogPosting schema** inyectado en cada post para rich snippets en buscadores
- **`error.hbs`** y **`error-404.hbs`:** Paginas de error propias en espanol con CTA de retorno y buscador, en lugar del fallback generico de Ghost
- **Seccion "Pero quizá te interesen estos posts"** en errores: muestra 3 posts destacados (con fallback a posts recientes)
- **Sin jQuery:** Removido del bundle (jQuery 3.5.1 desde CDN, ~87kb)
- **Sin Owl Carousel:** Reemplazado por scroll-snap CSS nativo + ~50 lineas de JS vanilla. Botones prev/next con estado disabled, swipe nativo en movil
- **`aria-label`** agregado a botones de navegacion del carrusel de featured
- **`aria-expanded`** sincronizado en el boton de menu hamburguesa (movil) para anunciar estado a lectores de pantalla
- **`aria-pressed`** y `aria-label` dinamico en el boton de theme toggle ("Cambiar a tema claro/oscuro" segun estado)
- **Share hibrido:** En desktop se muestran botones rapidos de WhatsApp y Telegram al lado del boton Share (que abre el modal de Ghost con Twitter/Facebook/LinkedIn/Bluesky/Copy link). En movil/tablet, el boton Share dispara la hoja nativa del SO (`navigator.share`) y los botones rapidos se ocultan
- **Barra de progreso de lectura:** Linea fina arriba del viewport (color accent) que se llena conforme el lector avanza por el cuerpo del post. Solo en posts
- **Tabla de contenidos (TOC) plegable:** Aparece debajo de la imagen del post para posts de 8+ minutos de lectura. Lista H2 y H3 (H3 indentados), sin numeracion. Scroll suave al hacer click. Excluye headings dentro de cards de Ghost (signup, CTA, etc.) y se oculta si el post tiene menos de 2 headings utiles. Setting custom `show_table_of_contents` para activar/desactivar globalmente
- **TOC sticky a la derecha en pantallas grandes (>=1400px):** El TOC inline se transforma en un panel fijo a la derecha del contenido principal, con su propia barra de scroll. Aparece con fade conforme el lector entra al cuerpo del post (reading-progress > 0%) y desaparece con fade al llegar al final (reading-progress = 100%) para no chocar con related posts/footer
- **TOC con heading activo destacado:** Conforme el lector hace scroll, el heading visible en el tercio superior del viewport se marca en el TOC con color accent y peso semibold. Usa `IntersectionObserver`, sin polling
- **Boton "Copiar codigo"** en cada bloque `<pre>` dentro de posts. Icono clipboard que cambia a check verde por 2 segundos al copiar. Estado por defecto translucido, se intensifica al hover sobre el bloque. Compatible con Prism (usado para syntax highlighting via code injection)
- **Seccion "Sigue leyendo {serie}"** al final del post (antes de related posts). Trae 3 posts al azar del mismo `primary_tag`, excluyendo el actual. No se muestra si la serie tiene menos de 3 posts adicionales. Cards con feature image grande y titulo, hover con zoom sutil de imagen y cambio de color del titulo
- **404 narrativo para members logueados:** Cuando un member visita una URL inexistente, ve un mensaje propio del universo del Grimorio en lugar del 404 generico. CTAs y posts sugeridos siguen iguales para ambos
- **Saludo de bienvenida en home para members:** "Bienvenido al Grimorio, {nombre}" arriba del feed. Pool de 10 frases distintas y 6 prefijos invariables (joven/alquimista/ilustre/venerable/honorable/noble) que se eligen al azar en cada visita. El nombre va destacado en color accent. Si el member no tiene nombre configurado, se usa "joven aprendiz" sin prefijo
- **Aniversario del member en home:** Linea sutil bajo el saludo: "Llevas X dias/meses/años en el Grimorio". Calculado desde `created_at` (fetch a `/members/api/member/` ya que Ghost no expone ese campo en Handlebars). No aparece para members con menos de 1 dia
- **Despedida personalizada al final del post:** Solo para members logueados. Mismo sistema de prefijos random que el saludo, con pool de 10 frases de cierre ("Otro pergamino completado", "Hasta el proximo pergamino", etc.). Centralizado: prefijos y funcion de render compartidos entre saludo y despedida en `assets/js/main.js`
- **Traduccion al espanol (`locales/es.json`) con tono del Grimorio:** "pergaminos" para posts, "Aprendices" para members y textos tematicos en la pagina de sitio privado ("Acceso del guardian del Grimorio", "¡Ya eres aprendiz del Grimorio!"). Errores y campos de formulario se mantienen neutros para no perder claridad
- **Titulo de comentarios traducible:** El heading "Member discussion" pasa por `{{t}}` (en el original esta hardcodeado en ingles) y se muestra como "Conversacion entre Aprendices"
- **Partial `member-name` reutilizable:** Centraliza el fallback "joven aprendiz" cuando `@member.name` esta vacio. Usado tanto en 404 como en saludo del home

## Configuracion en Ghost Admin

- **Accent color:** El tema lo fija con su paleta, asi que el valor de Settings > Design > Brand no cambia el acento del sitio
- **Theme settings disponibles** (Settings > Design > Site-wide):
  - Navigation layout (Logo on the left/middle/Stacked)
  - Title font / Body font (sans-serif moderno o serif elegante)
  - Color scheme (Auto/Light/Dark)
  - Logo blanco para dark mode
  - Mostrar featured posts en home + titulo personalizable
  - Mostrar autor / reading time / related posts / tabla de contenidos en cada post
  - Mostrar la imagen destacada en la pagina de tag (desactivado por defecto)

## Deploy

Deploy automatico via GitHub Actions al hacer push a `main` (`.github/workflows/deploy-theme.yml`).

- Usa `TryGhost/action-deploy-theme@v1.6.6`
- Cache de `node_modules` con `actions/cache@v4` y key del hash de `package-lock.json`. Cuando hay cache hit, salta `npm ci` completamente (~13s ahorrados por run). Solo se reinstala cuando cambia el lock

Secrets requeridos:
- `GHOST_ADMIN_API_URL`
- `GHOST_ADMIN_API_KEY`

## Desarrollo

```bash
npm install
npm run dev
```

Los archivos CSS source estan en `/assets/css/` y se compilan con Gulp a `/assets/built/`.

**Traducciones:** `gulp build` regenera `locales/en.json`, `locales/context.json` y los demas idiomas que trae el paquete `@tryghost/theme-translations`, asi que no se editan a mano. Los overrides locales van en `locales-local/<idioma>.json` (hoy `fr.json`, con traducciones del upstream que el paquete aun no publica; se puede borrar cuando el paquete las incluya). `locales/es.json` no viene en el paquete y se edita directamente.

## Pruebas locales con Docker

Stack local con Ghost 6 + MySQL 8 para renderizar el tema sin depender del blog en produccion. El repo se bind-montea como `themes/dawn` en el contenedor, asi que editar `.hbs` se refleja al siguiente request.

**Levantar el stack:**

```bash
docker compose up -d
```

Ghost queda disponible en `http://localhost:2368` (admin en `/ghost`). MySQL es efimero (sin volumen), Ghost usa un volumen `ghost_content` para que el entrypoint pueda inicializar `/var/lib/ghost/content/` correctamente.

**Poblar con datos de prueba:**

```bash
npm run populate
```

Compila los assets primero (hook `prepopulate` → `gulp build`, para que Ghost no sirva un bundle viejo) y ejecuta en orden:
- `populate:admin` — espera a Ghost, crea owner (`owner@local.test` / `aprendizlocal`), crea integracion `Local Seed`, guarda el admin API key en `.ghost-local.json` (gitignored), activa el tema y configura branding (accent `#8b5cf6`, locale `es`, description).
- `populate:users` — 4 members con distintas variantes (con/sin nombre, con notas).
- `populate:articles` — 7 posts cubriendo casos de render: featured con cover, sin cover, members-only, paid-only, serie de 3 partes (para `series-posts.hbs`), draft. Mas 1 page.

Cada subcomando se puede correr suelto (`npm run populate:users`, etc.). Todo el populate es **idempotente**: se puede re-ejecutar sin crear duplicados (la key se revalida contra la API, el owner/integracion se reusan, el branding solo se escribe si hay drift, y members/posts/pages se saltan si ya existen — members por email, posts y pages por titulo).

**Logins:**

- **Ghost Admin** (`http://localhost:2368/ghost`): `owner@local.test` / `aprendizlocal`. El 2FA pide un codigo de 6 digitos que llega a Mailpit (`http://localhost:8025`).
- **Sign in del sitio** (portal de members): solo para members (`aprendiz1@local.test`, etc.); envia magic link a Mailpit. El owner **no** es member — intentar entrar ahi con `owner@local.test` da "no existe".

**Reset completo** (nuke MySQL + volumen `ghost_content` + state local):

```bash
docker compose down -v
rm .ghost-local.json
```

## Upstream

Fork de [TryGhost/Dawn](https://github.com/TryGhost/Dawn). Para traer actualizaciones:

```bash
git remote add upstream https://github.com/TryGhost/Dawn.git
git fetch upstream
git merge upstream/main
```

Algunos archivos divergen significativamente del upstream (`assets/js/main.js`, `partials/featured-posts.hbs`, `default.hbs`, multiples CSS): esperar conflictos al mergear.

Conflictos habituales y como resolverlos:

- **`assets/built/*`** (modificado en upstream, borrado aqui): `git rm` sobre esos archivos; estan en `.gitignore` y el deploy los compila
- **`package.json`:** tomar las versiones nuevas de las dependencias y conservar nombre, version, settings custom, scripts de `populate` y `@tryghost/admin-api`
- **`package-lock.json`:** upstream usa pnpm, asi que el lock de npm no se actualiza con el merge. Correr `npm install` y commitear el lock, o `npm ci` fallara en el deploy

Despues del merge: `npx gulp build` y `npm test` (gscan) antes de hacer push.

## Licencia

[MIT](LICENSE) (heredada del tema original).
