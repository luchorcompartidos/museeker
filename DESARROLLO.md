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
| Estado | Prototipo: los 6 criterios, su combinación con % de coincidencia, la Red de músicos, el reproductor y Mis artistas con datos reales |
| Última versión (Release) | v0.0.10 — 2026-12-16 |
| Se conecta con | MusicBrainz, ListenBrainz, Deezer y Wikidata (APIs públicas, sin clave) |
| Dispositivos viejos (Android 5/6) | No aplica (sin APK) |
| Guías del repo home que aplican | ESTANDAR-VERSIONES.md; de GUIA-TECNICA.md: "Web instalable (PWA)", "Entorno de Claude para probar", "Datos públicos de referencia" |

## 2. Etapa actual
**Etapa 6 — Cierre y mejoras de criterios (v0.0.7):** sumada a `mapa-apps.md`; falta la fila en la planilla de Mi Panel. Las mejoras de criterios están hechas; falta probarlas con datos reales en la web publicada.

## 3. Pendientes (en orden: el primero es la próxima tarea)
1. **Etapa 6 — Cierre:** fila de Museeker en la pestaña «Accesos» de la planilla de Mi Panel (cuenta luchor.compartidos). — listo cuando: aparece en Mi Panel.
2. **Prueba con datos reales (v0.0.10):** artistas de referencia arriba (caso Mammut + Islandia + Rock: que Mammút salga arriba con sus datos y no entre los resultados, y que el «Por qué» de Artistas explique el motivo); regiones e idiomas múltiples, Texto libre, % de coincidencia y reordenar criterios en la web publicada; caso Mammút (Islandia) corregido en v0.0.8: probar que aparece con Procedencia Islandia combinada con otro criterio.
- Más adelante: criterio libre con IA (necesita una clave del usuario detrás de Apps Script, como Job Post).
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
- 2026-12-16 Países e idiomas se buscan siempre por código (ISO y Wikidata), nunca por nombre: «Español», «Castellano» y «Spanish» son lo mismo. Los textos que sí se buscan por nombre se amplían a varios idiomas: provincia/ciudad (áreas de MusicBrainz con sus alias), géneros (etiquetas en inglés y nombres de Wikidata en inglés, castellano y portugués) y Texto libre (ítems de Wikidata buscados en castellano e inglés, con su nombre en inglés para las etiquetas).
- 2026-12-16 Procedencia e Idioma (v0.0.7): selección múltiple (`cv.origen` lista de países/regiones, `cv.idioma` lista de códigos o familias `g:<nombre>`; los valores viejos de texto se pasan solos). Elegir una región o familia entera aplica todos sus países o idiomas. Tope de 24 países consultados en Wikidata por criterio. Norteamérica = Estados Unidos, Canadá y México (México también en Latinoamérica).
- 2026-12-16 % de coincidencia (v0.0.7): cada criterio pesa según su lugar (con n criterios: n, n-1… 1) por la fuerza del vínculo (0 a 1): parecidos de ListenBrainz de 1 a 0,5 según el puesto; Idioma 1 si canta en el idioma, 0,7 si solo es de un país donde se habla; Género = géneros cumplidos / pedidos; Red 1 integrante, 0,8 otros vínculos; Texto libre 1 instrumento o tema, 0,9 otros vínculos o etiqueta, 0,6 título de canción. Ordena Combinado en los dos modos.
- 2026-12-16 Texto libre (v0.0.7): sin IA (no hay forma de usarla sin una clave expuesta). Busca en Wikidata artistas vinculados al texto (instrumento P1303, género, tema, influencia, premio, sello, ocupación), etiquetas de MusicBrainz y títulos de canciones. Las letras completas no se pueden buscar con fuentes gratis y sin clave.
- 2026-12-16 Artistas que faltan (v0.0.8, caso Mammút): Wikidata no tiene país de muchas bandas chicas y solo se traen los más conocidos de cada país (150 por país, por cantidad de wikis); por eso Procedencia suma siempre MusicBrainz (hasta 200 por país) y, al cruzar, se piden país y etiquetas a MusicBrainz por id (`arid:"…"` entre comillas, de a 100). La consulta por país con `P740/P17` (lugar de formación) pasaba los 30 s: queda solo `P495|P17`. `mbFirst`: coincidencia exacta sin tildes, la tilde escrita se respeta, desempate por wikis, aviso de homónimos y país entre paréntesis.
- 2026-12-16 Cadena de criterios (v0.0.9): el criterio que se suma (desde la lista o con «Usar en Buscar» de la Red) entra arriba de todo, como el primero. Al tocar «Buscar recomendaciones» se sacan los criterios vacíos (`critEmpty`: sin texto, sin países ni provincia, sin idiomas; Artistas no cuenta como vacío si usa favoritos) y se busca sin ellos; si quedan todos vacíos, se queda en Buscar. Al cambiar Género se redibujan solo sus chips (redibujar toda la pantalla se comía el clic en «Buscar»).
- 2026-12-16 Artistas de referencia (v0.0.10): los artistas que se eligen en Artistas (escritos o favoritos) y en Red se registran con `addRef` y van aparte, arriba de los resultados de todas las pestañas, con sus datos (`loadRef`: MusicBrainz `inc=artist-rels+tags+genres`, Wikidata idioma P1412, géneros P136 y país, e idiomas de sus discos de MusicBrainz). Se sacan de Combinado y de cada pestaña (`refKeys`/`isRef`). Artistas pasa a verificable: si el candidato no está entre los parecidos de ListenBrainz pero comparte géneros o etiquetas con el de referencia, lo cumple en parte (fuerza 0,3 a 0,5). Cada criterio no cumplido dice su motivo (`missWhy`).
- 2026-12-16 Resultados en una sola página: sin «Ver más» ni tope de 60 por pestaña. «Gusto» se llama «Artistas» (la clave interna sigue siendo `gusto`).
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
