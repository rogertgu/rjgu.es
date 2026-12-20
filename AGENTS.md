# rjgu.es

## Objetivo
Web personal/portfolio de Rogert Guevara (Network Solutions Engineer) en https://rjgu.es, en español (`/`) e inglés (`/en/`). Sitio estático sin framework; el build solo copia lo público y genera las páginas de los episodios del podcast.

## Ubicación y estructura
- Ruta: `~/work/rjgu/rjgu.es` (TARS-11). Remoto: `git@github.com:rogertgu/rjgu.es.git` (privado), rama `main`.
- `index.html` (ES) y `en/index.html` (EN): contenido duplicado; cualquier cambio de contenido o estructura va en ambos.
- `css/styles.css`: todos los estilos, Inter para títulos y texto, JetBrains Mono en detalles técnicos. Tema oscuro por defecto; claro con `[data-theme="light"]` en `<html>`, fijado antes de pintar por un script en el `<head>` (clave `preferred-theme` en localStorage).
- `js/`: `main.js` (menú, enlace activo, tema, aparición `.reveal`, año), `cutrepodcast.js` (lista completa de episodios con reproductor en `/cutrepodcast/`, desde `https://cutrepodcast.rjgu.es/episodes.json`).
- `cutrepodcast/index.html` (ES) y `en/cutrepodcast/index.html` (EN): página del podcast con todos los episodios (enlace directo `#ep-N`). La tarjeta de la portada solo enlaza aquí y al RSS.
- `scripts/podcast-pages.mjs`: al construir `_site/` genera `/cutrepodcast/ep-N/` (solo ES; el podcast es en español) desde `episodes.json` y `transcripts/ep-NNN.txt` del bucket: audio, transcripción, fuentes, anterior/siguiente y JSON-LD `PodcastEpisode`. Los episodios con transcripción van al sitemap (desde 2026-10-24 son todos); uno sin ella saldría en `noindex`. Añade `data-pages` a la lista para que `cutrepodcast.js` enlace cada título. Si el JSON o una transcripción fallan, el build falla (no se despliega y sigue la versión anterior). Todo el texto del JSON se escapa; las fuentes solo se enlazan si son http(s).
- `fonts/`: JetBrains Mono variable (subset latin, OFL) alojada en la propia web. Sin Google Fonts ni Font Awesome; iconos en SVG en línea y flechas con máscaras CSS (`.arrow-ext`, `.arrow-right`, `.arrow-down`).
- `service-worker.js` + `manifest.json` (PWA); los iconos están en `img/icons/`.
- `cv/`: CV en HTML (`es.html`, `en.html`, `cv.css`), A4 de una página, mismo estilo que la web en claro. Los PDF se generan con `scripts/build-cv.sh` (Chrome headless) → `Rogert-Guevara-CV.pdf` (ES) y `Rogert-Guevara-CV-EN.pdf` (EN). Usa `fonts/inter-latin-wght.woff2` (Inter, OFL) en el CV y la web.
- `scripts/build-site.mjs`: **lista blanca** de lo que se publica → `_site/`. Lo demás (AGENTS.md, README, scripts, `cv/`, tests…) no se despliega. Un fichero público nuevo hay que añadirlo aquí.
- `scripts/validate.mjs`: construye `_site/` y lo valida (JSON, sintaxis JS, `<main>`/un `<h1>`, referencias locales, manifest y precache del SW, y que no se publique nada interno).
- `tests/site.spec.mjs` + `playwright.config.mjs`: pruebas de humo en Chromium (escritorio y móvil) contra `_site/`; el JSON del podcast sale de `tests/fixtures/episodes.json`. `.htmlvalidate.json`: reglas de `html-validate`.
- `404.html`: página de error propia; rutas absolutas porque GitHub Pages la sirve en cualquier URL.
- `lofi/` (Rogert's Homelab Live, escena pixel-art) **retirado el 2026-12-20**: ni tarjeta ni `/lofi/` (da 404). La lista blanca ya no lo incluye y `validate.mjs` falla si `_site/lofi` reaparece. Para recuperarlo: `git show 609fcb7:lofi/…` (último build publicado, con `img/lofi.png` y la tarjeta en `index.html`/`en/index.html`) o `tools/deploy-rjgu.sh` en `~/projects/homelab-live`, y volver a añadir `lofi` a `PUBLIC` en `build-site.mjs`.

## Cómo ejecutar / probar / desplegar
```bash
npm ci                             # Playwright + html-validate (solo desarrollo)
npx playwright install chromium    # la primera vez
npm run check                      # test (Playwright, ~20 s) + validate + lint:html
npm run validate                   # solo la validación estática (construye _site/ con el podcast real: necesita red)
PODCAST_FEED=tests/fixtures/episodes.json npm run build   # _site/ sin red, con el podcast de prueba
npm run serve                      # sirve _site/ en http://127.0.0.1:8765/
scripts/build-cv.sh                # regenera los PDF del CV en la raíz
scripts/build-cv.sh /tmp/preview   # o en otra carpeta para previsualizar
```
- Despliegue: GitHub Actions (`.github/workflows/deploy.yml`): en cada push y PR, Playwright (con `_site/` del fixture del podcast) y después validación + `html-validate` del `_site/` real; en push a `main` sube ese `_site/` a GitHub Pages. También se rehace y despliega L-V a las 06:30 y 12:30 UTC (cron, para publicar las páginas de los episodios nuevos; el cron de GitHub puede llegar con horas de retraso) y cuando el pipeline del podcast publica, edita, retira o restaura un episodio (paso «Rehacer rjgu.es» de `daily.yml`/`jobs.yml` en `rogertgu/cutrepodcast`, que lanza `deploy.yml` con `workflow_dispatch`; secreto `RJGU_DEPLOY_TOKEN` allí). Si fallan las pruebas no se despliega. `CNAME` = `rjgu.es`. DNS en Cloudflare **sin proxy** (nube gris) desde 2026-10-11: `rjgu.es` A/AAAA → IPs de GitHub Pages y `www` CNAME → `rogertgu.github.io`; HTTPS con el certificado de GitHub (Let's Encrypt).
- **Hacer push a `main` publica la web en producción.**
- En local `/cutrepodcast/` muestra el mensaje de error (con el enlace al RSS): el CORS del bucket R2 solo admite el origen `rjgu.es`. Para probar con datos, descargar el JSON y servirlo con `page.route` de Playwright.

## Estado actual
(Actualizado 2026-12-20)
- Rama `propuesta-portada-personal`, sin desplegar. Portada ES/EN con retrato, ubicación y proyectos antes de Sobre mí. Se retira el diagrama genérico. Inter local, SW v13. Portada y CV sin perfil de GitHub, contacto con opción de copiar el correo.
- Publicadas (2026-10-24) las páginas por episodio del podcast (`/cutrepodcast/ep-N/`): CI verde (run 40079138749, 49 pruebas); verificado en producción: 34 páginas (11 en el sitemap, 1-23 en `noindex`), la lista ES/EN enlaza las 34, `ep-99` da 404, SW v10 y ningún enlace a iVoox.
- Ep. 1-23 transcritos (2026-10-24, en el repo del podcast): las 34 páginas son indexables y están en el sitemap (verificado en producción tras el deploy 40095883542). El aviso podcast → rjgu.es está programado; falta el secreto `RJGU_DEPLOY_TOKEN` en `rogertgu/cutrepodcast`.
- 2026-12-20: Proyectos solo con **FROGLM y Cutrepodcast** (decisión de Rogert, para una web más profesional). Quitadas las tarjetas de Rogert's Homelab Live (pixel-art lofi) y de Homelab (Hermes/OpenClaw); `/lofi/` deja de publicarse. SW v11.
- Publicado en rjgu.es el rediseño B ("ingeniería/terminal"): portada con topología + línea de estado, Sobre mí, Proyectos (en 2026-10: FROGLM, Cutrepodcast, Homelab con agentes Hermes/OpenClaw), Experiencia agrupada por empresa, Stack (sin porcentajes; `is-core` = especialidad principal) + certificaciones, Contacto.
- CV nuevo publicado: `Rogert-Guevara-CV.pdf` (ES, enlazado desde `/`) y `Rogert-Guevara-CV-EN.pdf` (EN, enlazado desde `/en/`), generados desde `cv/`.
- Publicada la página `/cutrepodcast/` (ES/EN, todos los episodios).
- Desde 2026-10-23 solo se publica `_site/` (lista blanca) y el CI valida y prueba antes de desplegar (primera ejecución OK: run 39907862227, 35 pruebas). Verificado en producción: los ficheros internos dan 404, 404 propia, SW v9, podcast con 33 episodios.
- Proxy de Cloudflare quitado (2026-10-11) porque los bloqueos de LaLiga cortan las IPs compartidas de Cloudflare en las operadoras españolas durante los partidos. `cutrepodcast.rjgu.es` (R2) sigue con proxy y sigue afectado. Marcha atrás: volver a poner los 9 registros (4 A, 4 AAAA de `rjgu.es` y el CNAME `www`) en «Proxied».
- `cutrepodcast.rjgu.es/` (raíz del bucket R2, que no tiene index) redirige con 302 a `https://rjgu.es/cutrepodcast/` mediante una Redirect Rule de la zona `rjgu.es` en Cloudflare (ruleset `http_request_dynamic_redirect`, regla `b03a9af2…`). Solo afecta a la ruta `/`.
- Certificado de GitHub Pages renovado el 2026-10-11 (Let's Encrypt, `rjgu.es` + `www`, caduca 2027-01-09; GitHub lo renueva solo) y `https_enforced` activo. Si vuelve a quedarse en `bad_authz`: quitar el dominio (`gh api -X PUT repos/rogertgu/rjgu.es/pages -F cname=null`), esperar a que `https_certificate` sea `null` y volver a ponerlo (`-f cname=rjgu.es`); la web da 404 mientras tanto (unos 3 min).

## Próximos pasos
0. Podcast: crear el token `RJGU_DEPLOY_TOKEN` (fine-grained, solo `rogertgu/rjgu.es`, permiso Actions: Read and write) y guardarlo como secreto en `rogertgu/cutrepodcast`; sin él, el paso «Rehacer rjgu.es» solo avisa y las páginas llegan con el cron.
1. CV: añadir formación e idiomas cuando Rogert los dé (no inventarlos) y, si los aporta, logros concretos por puesto en OmniAccess. Tras editar `cv/*.html`: `scripts/build-cv.sh`.
2. La doc del homelab (`~/homelab/infra/network/vlans.md`, 2026-09-27) sitúa MAMA y CRIS en la VLAN 24; Rogert dice (2026-10-11) que los agentes de terceros están aislados. Si se toca esa doc, actualizarla allí (otro repo).
3. Revisar con Rogert la portada y los CV antes de integrar en main. La web publicada aún enlaza a GitHub.
4. Si se quiere volver a enseñar el homelab o el lofi, decidir con Rogert cómo encaja en una web profesional (p. ej. una línea en Sobre mí en vez de tarjeta).

## Decisiones y restricciones
- Sitio estático sin framework ni compilación: `_site/` es una copia de los ficheros públicos (lista blanca) más las páginas de episodio que genera `scripts/podcast-pages.mjs`. Mantenerlo así salvo que se pida otra cosa.
- Rutas relativas (`img/...`, `../js/...` en `/en/`) para que funcione tanto en local como en Pages.
- Si cambian los ficheros que se cachean, actualizar la lista y subir `CACHE_NAME` en `service-worker.js` (ahora `portfolio-cache-v13`).
- Sin enlaces a iVoox desde 2026-10-24 (portada, `/cutrepodcast/` ES/EN y páginas de episodio) hasta que Rogert confirme que allí está arreglado el cambio de hosting (ver `~/work/rjgu/cutrepodcast/AGENTS.md`). Hay un comentario `<!-- iVoox: … -->` donde iba cada enlace; URL del programa: `https://www.ivoox.com/podcast-cutrepodcast-noticias-tecnologia_sq_f12725526_1.html`. Al restaurarlos, quitar la prueba «sin enlaces a iVoox».
- Las páginas de episodio se generan en el build, no se commitean (dependen del bucket, que cambia a diario o al retirar episodios desde el panel).
- La foto de la web es `img/profile.webp` (480 px); `img/profile.jpg` (800 px) solo para `og:image` y JSON-LD.
- Las capturas de Playwright (`.playwright-mcp/`) no se commitean.
- El SVG de la portada es decorativo: no poner nombres, IPs ni estructura real del homelab.
- Sin dependencias externas en tiempo de carga salvo el JSON del podcast.

## Registro
- 2026-10-10 — Claude Code — Recuperada la tarjeta del Cutrepodcast (ES/EN) con los últimos 3 episodios.
- 2026-10-11 — Claude Code — Commit de la limpieza pendiente (accesibilidad, SEO, JS sin uso eliminado, `validate.mjs`, iconos PWA) y creación de este AGENTS.md. Revisión de diseño y plan de rediseño.
- 2026-10-11 — Claude Code — Experiencia: línea de tiempo en una columna, agrupada por empresa (la sección pasa de 2.343 a 1.516 px de alto en escritorio).
- 2026-10-11 — Claude Code — Rediseño B ("ingeniería/terminal") en la rama `redesign-b`: CSS y JS reescritos, nueva estructura, fuente alojada en la web, eliminados config.yml/config-loader y 4 JS antiguos. Página en escritorio de ~8.300 a 4.724 px; en móvil de 10.162 a 6.904 px.
- 2026-10-11 — Claude Code — Homelab con agentes de IA; párrafo de Sobre mí recortado; CV rehecho en HTML→PDF (`cv/`, `scripts/build-cv.sh`), una página ES/EN, pendiente de aprobación.
- 2026-10-11 — Claude Code — Publicado el rediseño B y el CV nuevo (ES/EN) en rjgu.es.
- 2026-10-11 — Claude Code — Página `/cutrepodcast/` (ES/EN) con todos los episodios; tarjeta de la portada reducida a enlaces. Homelab: agentes de terceros aislados de la LAN (confirmado por Rogert).
- 2026-10-11 — Claude Code — Tarjeta "Rogert's Homelab Live" (enlace a `/lofi/`, ES/EN) a petición de la sesión de homelab-live.
- 2026-10-11 — Claude Code — Publicadas la página del Cutrepodcast y la tarjeta de Homelab Live; producción verificada (200 en todas las rutas, SW v8, CORS del JSON OK, 23 episodios).
- 2026-10-11 — Claude Code — Quitado el proxy de Cloudflare de `rjgu.es` y `www` (bloqueos de LaLiga); certificado de GitHub Pages reemitido (estaba en `bad_authz`; ~3 min de 404 al quitar y volver a poner el dominio). Verificado: 200 en todas las rutas, redirecciones `www`/http, certificado hasta 2027-01-09.
- 2026-10-11 — Claude Code — Redirect Rule en Cloudflare: la raíz de `cutrepodcast.rjgu.es` (404 de R2) lleva a `https://rjgu.es/cutrepodcast/`.
- 2026-10-19 — Claude Code — Revisión: el despliegue publicaba todo el repo (AGENTS.md, README, scripts…). Ahora solo `_site/` (lista blanca). Tests nuevos: validación sobre `_site/`, `html-validate` y Playwright (35 pruebas, escritorio + móvil) en CI. 404 propia, reglas de impresión y respaldo si `main.js` no carga. Foto en WebP (77→16 KB), `froglm.svg` optimizado (56→21 KB), SW v9. Borrados firebase.json, generate-icons.js, DEPLOY.md e `img/projects/`. Quitado "vuelve tras un año en pausa" del podcast. Miniatura del lofi rehecha (atardecer de verano) y pasada a PNG (104→32 KB).
- 2026-10-23 — Claude Code — Publicada la revisión y la miniatura nueva (rebasadas sobre el build de lofi 64ab5cb). CI verde a la primera; producción verificada.
- 2026-10-24 — Claude Code — Páginas por episodio del Cutrepodcast generadas al construir (transcripción, fuentes, JSON-LD, sitemap, `noindex` sin transcripción), enlazadas desde la lista ES/EN; CI reordenado (pruebas con fixture, despliegue con datos reales) y reconstrucción programada L-V. SW v10.
- 2026-10-24 — Claude Code — Quitados los enlaces a iVoox (portada, página del podcast y páginas de episodio) hasta que se arregle allí el hosting; el botón principal de `/cutrepodcast/` pasa a «Ver episodios».
- 2026-10-24 — Claude Code — Publicadas las páginas de episodio y la retirada de iVoox (fast-forward de `episode-pages` a `main`); producción verificada.
- 2026-10-24 — Claude Code — Ep. 1-23 del podcast transcritos (Gemini, 0,41 $) y web rehecha: 34 páginas indexables. Disparo de `deploy.yml` desde el pipeline del podcast (falta el token).
- 2026-12-20 — Claude Code — Web más profesional a petición de Rogert: Proyectos solo con FROGLM y Cutrepodcast (ES/EN). Quitadas las tarjetas de Homelab Live y Homelab, `lofi/` (~60 MB) e `img/lofi.png`, su CSS (`project-wide`, `project-media`, `project-shot`, `project-facts`, `.spec`) y la captura del precache (SW v11). Prueba nueva: solo esas dos tarjetas y `/lofi/` en 404.
- 2026-12-20 — Codex — Propuesta personal en rama separada. Validación estática con el feed real, lint de portadas y listas ES/EN, capturas de 320 a 1440 px y tres pruebas móviles (proyectos, tema y menú) correctas. Pendiente la suite completa. Para volver a la versión publicada, cambiar a main.
- 2026-12-20 — Codex — Retirado el perfil de GitHub de portadas, JSON-LD y CV ES/EN por decisión de Rogert. PDF de una página A4 verificados, sin enlaces al perfil. Puesto actual y experiencia en portada, textos de proyectos revisados y copia del correo probada con Playwright en escritorio y móvil. Sin desbordes de 320 a 1366 px. Validación con catálogo real correcta. El fixture de Playwright referencia tres audios simulados que no existen para la validación estática. Confirmado 404 de /lofi/ en producción. Pendientes suite completa y decisión de despliegue.
