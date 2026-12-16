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
| Estado | Prototipo: los 5 criterios, su combinación, la Red de músicos, el reproductor y Mis artistas con datos reales |
| Última versión (Release) | v0.0.6 — 2026-12-16 |
| Se conecta con | MusicBrainz, ListenBrainz, Deezer y Wikidata (APIs públicas, sin clave) |
| Dispositivos viejos (Android 5/6) | No aplica (sin APK) |
| Guías del repo home que aplican | ESTANDAR-VERSIONES.md; de GUIA-TECNICA.md: "Web instalable (PWA)", "Entorno de Claude para probar", "Datos públicos de referencia" |

## 2. Etapa actual
**Etapa 5 — Escuchar y preferencias: terminada (v0.0.6).** Falta probarla con datos reales en la web publicada.
- Próxima: Etapa 6.

## 3. Pendientes (en orden: el primero es la próxima tarea)
1. **Etapa 6 — Cierre:** sumarla a la caja de apps (`mapa-apps.md`) y a Mi Panel del repo home. — listo cuando: aparece en Mi Panel.
- Más adelante: guardar Mis artistas en Firebase para tenerlos en todos los dispositivos.
- Dudas abiertas: marca "Museeker" en el INPI (orientativo hecho; presentarla cuando quiera, no frena el desarrollo).

## 4. Decisiones vigentes
- 2026-12-16 Solo fuentes sin claves: MusicBrainz, ListenBrainz, Deezer (por JSONP, porque su API no permite CORS) y Wikidata. Last.fm queda descartado porque pide clave. Spotify y YouTube, solo para escuchar (links de búsqueda o embeds, sin API).
- 2026-12-16 Diseño: el del prototipo del chat anterior (tema oscuro, acento #F5B841, Inter + Space Grotesk), pasado a HTML/JS sin dependencias.
- 2026-12-16 Pensada para Argentina: la región por defecto es "Argentina".
- 2026-12-16 Red de músicos: se tira del hilo tocando cualquier nombre (banda, integrante o compañero). "Producciones y participaciones" sale de las relaciones a nivel disco de MusicBrainz (producción, ingeniería, mezcla, arreglos, tocó o cantó); las de canción quedan afuera para no multiplicar consultas. Topes: 15 bandas y 60 compañeros por artista.
- 2026-12-16 Criterios (Etapa 3): cada uno se edita en su tarjeta de Buscar y por ahora arma su propia lista de artistas (Resultados muestra una sección y una pestaña por criterio). Gusto: similares de ListenBrainz (API de similares de labs; si falla, la de radio por artista). Género: etiqueta de MusicBrainz (los géneros en castellano se traducen a la etiqueta en inglés) más el género de Deezer cuando hay equivalente. Procedencia: Wikidata (solo músicos o grupos, ordenados por cantidad de wikis) y MusicBrainz para provincia o ciudad. Idioma: Wikidata (personas que hablan el idioma y son de un país donde se habla, o grupos de esos países) y discos en ese idioma de MusicBrainz. Por ahora solo artistas: discos y canciones quedan para más adelante.
- 2026-12-16 Combinar (Etapa 4): la pestaña «Combinado» junta las listas de todos los criterios y suma, por artista, los criterios que cumple. Gusto y Red cuentan solo si el artista está en su lista; Procedencia, Idioma y Género también por sus datos (país, idioma y géneros de Wikidata, en consultas de a 50 artistas; país y etiquetas de MusicBrainz), con un tope de 300 candidatos revisados. «Todos»: solo los que cumplen todo (si no hay ninguno, se muestran los que cumplen más, con aviso); «alguno»: todos, primero los que cumplen más. Las otras pestañas siguen mostrando cada criterio por separado. Idioma por país es aproximado: una banda de Finlandia cuenta para sueco.
- 2026-12-16 Idiomas y regiones: idiomas nórdicos, africanos, de los Balcanes y Europa del Este (con «Serbocroata (ex-Yugoslavia)», que junta serbio, croata y bosnio), orientales y árabe, agrupados en el selector. Países por grupos y regiones nuevas (Países nórdicos, Escandinavia, Europa del Este, Balcanes y ex-Yugoslavia con la Yugoslavia de 1945-1992, África y sus dos partes, Medio Oriente, Mundo árabe, Asia y sus dos partes).

- 2026-12-16 Escuchar (Etapa 5): Preferencias elige plataforma (Spotify, YouTube o las dos) y forma de escuchar: «Botones» abre la búsqueda en la app; «Reproductor acá» abre una barra fija abajo con Spotify y YouTube embebidos. Sin APIs con clave: el id de Spotify y el canal de YouTube (`UC…` → lista de subidas `UU…`) salen de los links `url-rels` del artista en MusicBrainz; si no están, queda el botón para abrir afuera. La vista previa de Deezer (30 s de sus temas más escuchados) es un interruptor aparte y se pide siempre sin caché, porque sus links vencen.
- 2026-12-16 Mis artistas (Etapa 5): «☆ Favorito» y «Ya lo conozco» en cada resultado y en la Red de músicos. «Ocultar lo que ya conozco» saca a los conocidos de Combinado y de cada pestaña (con «Mostrarlos igual»). «Usar mis favoritos en Gusto» suma los 5 favoritos más recientes a los artistas de Gusto; si cambian con los resultados abiertos, aparece «Actualizar resultados». Preferencias lista los dos grupos y deja sacar artistas.

## 5. Datos técnicos de esta app
- Archivos principales: `index.html` (estilos, lógica, el módulo de MusicBrainz de la Red de músicos y los constructores de criterios `BUILD`), `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`.
- Estado guardado en `localStorage` con la clave `museeker_v1` (pantalla, criterios, modo, pestaña, plataforma, región, "ocultar lo que conozco", última búsqueda `netQ`, artista abierto `netId` y los valores de los criterios en `cv`). Cada pantalla también se abre por `#search`, `#results`, `#artist` (o `#artist/<id de MusicBrainz>`) o `#prefs`.
- Mis artistas: `localStorage` con la clave aparte `museeker_lib_v1` (`{ fav: {}, known: {} }`, clave = id de MusicBrainz o `n:` + nombre normalizado). Preferencias nuevas en `museeker_v1`: `listen` (`buttons`/`embed`), `deezer` y `useFavs`.
- Caché: IndexedDB `museeker`, almacén `mb`, clave = URL de la consulta, para todas las fuentes; MusicBrainz 30 días artistas y discos y 7 búsquedas, Deezer 7, ListenBrainz y Wikidata 14; si la red falla usa la copia vieja. Cola de MusicBrainz con 1,1 s entre consultas y hasta 5 intentos ante 503/429.
- Wikidata: una consulta SPARQL por país, de a 3 a la vez (con varios países juntos pasa los 60 s y da error 500). Para cruzar criterios: `crossFacts` hace una consulta con `GROUP_CONCAT` por cada 50 artistas (país P27/P495, idioma P1412, géneros P136).
- Fuentes de datos (todas sin claves): MusicBrainz `https://musicbrainz.org/ws/2/` (con `fmt=json`, máximo 1 consulta por segundo y caché local; el navegador no deja cambiar el User-Agent), ListenBrainz `https://labs.api.listenbrainz.org/similar-artists/json` y `https://api.listenbrainz.org/1/lb-radio/artist/`, Deezer `https://api.deezer.com/` con `output=jsonp`, Wikidata `https://query.wikidata.org/sparql?format=json`.
- Cómo se publica: push a main → GitHub Pages (Deploy from a branch: `main` / root).
- Cómo se prueba: Chrome headless + Playwright con servidor local (`--no-sandbox`, `--no-proxy-server`) y respuestas simuladas con `ctx.route` (desde el entorno de Claude no hay salida a las APIs); los datos reales, en la web publicada desde el navegador integrado. El service worker solo se registra con https.
- Releases: según `ESTANDAR-VERSIONES.md` del repo home (`[major]` / `[minor]` / `[patch]` / `[skip release]` en el commit; cambios que no tocan la app van sin release). El número va en `<meta name="app-version">` de `index.html`. Flujos: `release.yml` y `reemplazar-version.yml` (plantilla del repo home).
