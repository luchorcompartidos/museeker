# DESARROLLO — Museeker

> Se carga solo en cada chat (lo importa `CLAUDE.md`). Por eso: **corto**, idealmente menos de una página.
> Solo lo vigente: ficha, etapa, pendientes y decisiones que siguen en pie. Lo terminado y el historial van a `CHANGELOG.md`.
> Lecciones que sirven para otras apps: `plantilla/GUIA-TECNICA.md` del repo home, no acá.

---

## 1. Ficha rápida
| Campo | Valor |
|---|---|
| App | Museeker |
| Repo | luchorcompartidos/museeker |
| URL publicada | https://luchorcompartidos.github.io/museeker/ |
| Tipo | Web HTML instalable (PWA) |
| Estado | Prototipo: Red de músicos con datos reales; Buscar y Resultados con datos de ejemplo |
| Última versión (Release) | v0.0.3 — 2026-12-16 |
| Se conecta con | MusicBrainz (API pública, sin clave) |
| Dispositivos viejos (Android 5/6) | No aplica (sin APK) |
| Guías del repo home que aplican | ESTANDAR-VERSIONES.md; de GUIA-TECNICA.md: "Web instalable (PWA)", "Entorno de Claude para probar", "Datos públicos de referencia" |

## 2. Etapa actual
**Etapa 2 — Red de músicos con datos reales: terminada (v0.0.2).**
- Próxima: Etapa 3.

## 3. Pendientes (en orden: el primero es la próxima tarea)
1. **Etapa 3 — Gusto, género, procedencia e idioma:** similares con ListenBrainz; géneros con Deezer (JSONP) y los tags de MusicBrainz; país, región e idioma con MusicBrainz y Wikidata. — listo cuando: cada criterio se arma con datos reales.
2. **Etapa 4 — Combinar criterios:** "todos" o "alguno", orden por cantidad de criterios cumplidos y el "Por qué" real de cada resultado. — listo cuando: los resultados salen de la cadena real de criterios.
3. **Etapa 5 — Escuchar y preferencias:** botones o reproductor embebido de Spotify y YouTube según la preferencia (vista previa de Deezer como opción); favoritos y "ya lo conozco" guardados en el dispositivo (más adelante, quizás en Firebase). — listo cuando: las preferencias cambian de verdad los resultados.
4. **Etapa 6 — Cierre:** sumarla a la caja de apps (`mapa-apps.md`) y a Mi Panel del repo home. — listo cuando: aparece en Mi Panel.
- Dudas abiertas: marca "Museeker" en el INPI (orientativo hecho; presentarla cuando quiera, no frena el desarrollo).

## 4. Decisiones vigentes
- 2026-12-16 Solo fuentes sin claves: MusicBrainz, ListenBrainz, Deezer (por JSONP, porque su API no permite CORS) y Wikidata. Last.fm queda descartado porque pide clave. Spotify y YouTube, solo para escuchar (links de búsqueda o embeds, sin API).
- 2026-12-16 Diseño: el del prototipo del chat anterior (tema oscuro, acento #F5B841, Inter + Space Grotesk), pasado a HTML/JS sin dependencias.
- 2026-12-16 Pensada para Argentina: la región por defecto es "Argentina".
- 2026-12-16 Red de músicos: se tira del hilo tocando cualquier nombre (banda, integrante o compañero). "Producciones y participaciones" sale de las relaciones a nivel disco de MusicBrainz (producción, ingeniería, mezcla, arreglos, tocó o cantó); las de canción quedan afuera para no multiplicar consultas. Topes: 15 bandas y 60 compañeros por artista.

## 5. Datos técnicos de esta app
- Archivos principales: `index.html` (estilos, datos de ejemplo, lógica y el módulo de MusicBrainz de la Red de músicos), `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`.
- Estado guardado en `localStorage` con la clave `museeker_v1` (pantalla, criterios, modo, pestaña, plataforma, región, "ocultar lo que conozco", última búsqueda `netQ`, artista abierto `netId` y `redName` del criterio Red). Cada pantalla también se abre por `#search`, `#results`, `#artist` (o `#artist/<id de MusicBrainz>`) o `#prefs`.
- Caché de MusicBrainz: IndexedDB `museeker`, almacén `mb`, clave = URL de la consulta; 30 días para artistas y discos, 7 para búsquedas; si la red falla usa la copia vieja. Cola con 1,1 s entre consultas y reintento ante 503/429.
- Fuentes de datos previstas (todas sin claves): MusicBrainz `https://musicbrainz.org/ws/2/` (con `fmt=json`, máximo 1 consulta por segundo y caché local; el navegador no deja cambiar el User-Agent), ListenBrainz `https://api.listenbrainz.org/1/`, Deezer `https://api.deezer.com/` con `output=jsonp`, Wikidata `https://www.wikidata.org/w/api.php` y `https://query.wikidata.org/sparql` con `origin=*`.
- Cómo se publica: push a main → GitHub Pages (Deploy from a branch: `main` / root).
- Cómo se prueba: Chrome headless + Playwright con servidor local (`--no-sandbox`, `--no-proxy-server`) y respuestas de MusicBrainz simuladas con `ctx.route` (desde el entorno de Claude no hay salida a musicbrainz.org); los datos reales, en la web publicada desde el navegador integrado. El service worker solo se registra con https.
- Releases: según `ESTANDAR-VERSIONES.md` del repo home (`[major]` / `[minor]` / `[patch]` / `[skip release]` en el commit; cambios que no tocan la app van sin release). El número va en `<meta name="app-version">` de `index.html`. Flujos: `release.yml` y `reemplazar-version.yml` (plantilla del repo home).
