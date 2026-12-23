# Historial de cambios — App Viajes Marcos & Mery

---


## 2026-12-23 (PC del trabajo) — Copia de recuerdo del viaje terminado

Marcos pidió una copia exacta de la app para tenerla de recuerdo y de ejemplo, sin que las versiones de otros destinos la pisen.
- **Comprobado:** producción y archivos locales idénticos (`index.html`, `sw.js`, `manifest.json`, CSS y los tres JS).
- **Copia:** `08_Scripts/App Viajes - Vietnam y Camboya 2026 (RECUERDO)/app`, los 324 archivos (todo menos `.git`), comparada e idéntica, en solo lectura; `LEEME.md` al lado. Se abre con doble clic en `app/index.html` (probado en Chrome).
- **Etiqueta de git** `viaje-vietnam-camboya-2026` sobre `ea6b51d`.
- **Código sin cambios.** Aviso de app congelada en `CLAUDE.md`, `CONTINUIDAD.md` y `COORDINACION_SESIONES.md` (posteriores a la copia).

### 2ª parte (23-dic) — Guardar y recuperar lo que hay en cada móvil (PUBLICADO el mismo día)

Pedido de Marcos: las notas, marcas, localizadores y enlaces a documentos solo están en cada móvil y no entran en la copia.
- **Info › Mi viaje**, al final: resumen de lo guardado (`backupSummary`), **Guardar copia** (`exportBackup`: archivo `copia-viaje-<viaje>-<persona>-<fecha>.json`; en iPhone, por el menú Compartir) y **Recuperar copia** (`importBackup`, `restoreBackup`: enseña lo que trae y lo que hay, pide confirmación y sustituye, con el mismo `mergeUserState` de las actualizaciones). Un archivo que no es de la app, o con identificadores raros, se rechaza sin cambiar nada.
- **Probado** en local a 375 px: guardar, vaciar y recuperar deja los datos idénticos; cuatro archivos no válidos rechazados; sin errores. No probado en un móvil real.
- `app.js?v=201`. **El archivo no va al repo** (lleva localizadores y enlaces privados).

## 2026-10-29 (PC del trabajo) — «Docs» pasa a «Info», con Guía práctica y Urgencias (PUBLICADO el mismo día)

**Contexto.** El 28-oct por la tarde, una sesión en el PC de casa dejó en la **raíz de MEGA** (fuera de la carpeta de la app y del repo) dos documentos de investigación: `INFO_GUIA_PRACTICA_VIAJE_CLAUDE_2026.md` (emergencias, fronteras, transporte, internet, dinero, con fuentes) y `GUIA_TARJETAS_CAJEROS_VIETNAM_CAMBOYA_2026.md` (tarjetas, comisiones y cajeros). No tocó la app. Revisados el 29-oct: casi todo coherente con la app y útil; dos datos discrepantes (tarjeta de llegada de Vietnam y plazo del pase de Angkor) y un error menor (dice que el impreso de María pone 22:00 para el bus Hue→Tam Coc; pone 22:30).

**Pedido de Marcos:** meter esa información resumida en la app, cambiar «Docs» por «Info» y ordenar la pestaña, que veía «un cajón desastre». Aprobó la propuesta de tres secciones (maqueta en la conversación) y pidió **las tarjetas en genérico**: sin nombres de bancos ni datos o cifras de sus tarjetas (el repo es público).

**Comprobado antes de escribir (búsqueda del 29-oct):**
- **Tarjeta de llegada de Vietnam (PAI):** el anuncio oficial del Ministerio de Seguridad Pública y la embajada en India la presentaban como **voluntaria** (piloto en Tan Son Nhat); guías posteriores discrepan sobre si en Noi Bai ya es obligatoria. La app deja de decir «obligatorio»: «gratis, en las 72 h previas; las fuentes no se ponen de acuerdo: hacedla igual» (día 7, tarea `pre3b`, `p02`, avisos y Guía). Y la entrada del 16-nov **por el río** ya no pide su QR (es de los aeropuertos): «preguntad a Hang Chau si os piden algo más».
- **Pase de Angkor de 3 días:** guías recientes citan la web oficial con **7 días** de plazo; las antiguas, 10. Corregido en el día 11 («la web oficial habla ahora de 7 días; con el 11, 12 y 13 seguidos da igual»).

**Qué cambia:**
- **Barra inferior:** «Docs» → **«Info»**, con icono de información. Cabecera «Info». La ruta interna sigue siendo `docs`.
- **Info › Mi viaje:** la **próxima reserva destacada** arriba (horario, compañía, localizador o botones del hotel); debajo «Todas las reservas», plegadas como antes, cuyo resumen dice ahora cuántos localizadores faltan en ese móvil («🔒 0 de 15…»); y **Mis documentos** en tarjetas de dos columnas: las propias (un toque abre el enlace o pide pegarlo; ⋯ para cambiar enlace, renombrar, **marcar como comprobado** —antes era una casilla— o borrar) y **tarjetas sugeridas** (pasaportes, seguro, billetes, eVisa, hoteles; `SUGGESTED_DOCS`) que se crean al pegar su enlace.
- **Info › Guía:** 4 temas plegables (uno abierto a la vez, se recuerda cuál): **Fronteras y papeles** (sustituye a la antigua sección «Visados», que estaba escrita dentro de `app.js`), **Dinero y tarjetas**, **Transporte y timos**, **Internet y móvil**, y **Consejos generales** (los 8 `TRAVEL_TIPS` que no estaban ya dentro de un tema). Cada punto lleva su fiabilidad (**Oficial** / **Orientativo** / **Confirmar allí**) y cada tema sus fuentes (marcadas como enlaces que necesitan conexión). Novedades útiles: el margen del shuttle de Siem Reap (aterrizaje 16:55, recogida 17:30), el 4 % de Grab con tarjeta extranjera, qué cajeros probar en cada país, la frontera del Mekong (sellos y pasaportes), el roaming de la UE que no vale allí, qué guardar en el móvil.
- **Info › Urgencias:** teléfonos del **país en el que se está ese día** en botones grandes (los dos países fuera del viaje), teléfonos de la policía para extranjeros de Camboya (`EMERGENCY_EXTRA`), embajada y consulado, alojamiento de esta noche, seguro y **«¿Qué ha pasado?»**: 6 situaciones con pasos cortos (me encuentro mal, pasaporte perdido —con lo del permiso de salida de Vietnam—, robo de móvil o tarjeta, nos hemos separado, perdimos un transporte, tormenta o barco poco seguro).
- **Hoy:** avisos de la víspera (`GUIDE_REMINDERS`): 9-nov (confirmar cuánto espera el shuttle), 13-nov (llegada a las 04:30), 15-nov (frontera del Mekong), 26-nov (parte del mar y recogida de Lan Ha). El aviso de vuelo dice «los papeles de cada frontera, en Info › Guía».
- **Contenido en `guia.js`** (regla de la guía de migración): `TRIP_GUIDE`, `GUIDE_CHECKED`, `EMERGENCY_HELP`, `EMERGENCY_EXTRA`, `GUIDE_REMINDERS`, `SUGGESTED_DOCS` y `enGuia` en `TRAVEL_TIPS`. Quitados de `app.js` la sección de visados y `buildTipsHTML`, y de `styles.css` los estilos que ya no se usaban (antigua lista de documentos, visados, aviso de Drive). Textos de «Docs» cambiados a «Info» en `data.js` y `guia.js`. Y, por la misma regla de las tarjetas en genérico, las dos notas de pago con el móvil (días 7 y 10) dicen «vincular la tarjeta principal» en vez de «vincular la Revolut» (en «Qué llevar» queda «Revolut / Wise» como ejemplo de tipo de tarjeta).

**Probado** (servidor local, 375 px): las 5 vistas, las tres secciones de Info con todo desplegado y los 26 días, en claro y en oscuro, sin errores, sin «undefined» ni desbordes; contraste de todo lo nuevo ≥ 4,5:1 en los dos temas; Urgencias simulando el 8, 11 y 13-nov (sale solo Vietnam o solo Camboya, y el alojamiento correcto o el siguiente si se duerme en el bus); avisos del 6, 9, 13, 15 y 26-nov; alta de un documento sugerido; un solo tema de la Guía abierto a la vez; **sin conexión** con `tools/servidor_ruta_produccion.py` apagado (las tres secciones abren). El emoji 🧭 de la pestaña salía como un cuadrado en Windows: cambiado por 📖.

Versiones de la 1ª parte: `styles.css?v=115`, `app.js?v=198`, `data.js?v=93` (`DATA_VERSION` 92), `guia.js?v=6`. Las tres partes se publicaron juntas el 29-oct, cuando Marcos lo aprobó («Publícala»).

### 2ª parte (29-oct) — Documentos del viaje: carpeta de Drive ordenada y enlace para cargarlos en la app

Marcos usa el Google Drive del trabajo (cuenta de empresa) para los documentos: `G:\Mi unidad\VARIOS\DOCUMENTOS VIAJE` (Drive para escritorio). Pidió «organízalos y mételos dentro de la app».
- **Los archivos NO van dentro de la app** (el repo es público): se guardan los enlaces de Drive, solo en cada móvil (`trip.documents`, como los localizadores).
- **Carpeta ordenada** (renombrados con el mismo formato y `entradas Angkor.pdf` a su subcarpeta; el enlace de cada archivo no cambia al renombrar o mover, comprobado con su id): `PASAPORTES/Pasaporte - Marcos|María`, `VISADOS/eVisa Camboya - Marcos|María`, `PERMISO DE CONDUCIR/Carnet de conducir - Marcos`, `CERTIFICADO DE VACUNAS/Certificado de vacunas - Marcos|María`, `ENTRADAS/Entradas Angkor` y `DOCUMENTOS IDENTIDAD` (vacía). **El carnet de conducir de María no está**: en Drive solo hay intentos en la papelera. Faltan también la póliza del seguro, los billetes y las reservas de hoteles.
- **Enlace de carga** (`importDocsFromHash`, `docLinkUrl` en `app.js`): `…/viajes-marcos-mery/#docs=<lista>`. La lista (base64url de `[[nombre, categoría, destino]]`; destino = id de archivo de Drive, `f:` + id de carpeta o una dirección https) va tras el `#`, que el navegador no manda al servidor: no pasa por GitHub ni queda en el repo. Al abrirlo, la app pregunta («¿Añadir N documentos…?» con la lista), añade o actualiza (sin duplicar, por nombre o enlace), limpia la dirección y abre Info › Mi viaje. También funciona con la app ya abierta (`hashchange`). Solo acepta destinos https o ids de Drive; `openDoc` solo abre `http(s)` (antes abría cualquier cosa pegada). Probado: 9 documentos añadidos, segunda carga sin duplicar, `javascript:` rechazado, categoría desconocida → «Otros», enlace roto → «no se puede leer».
- **Mis documentos:** categorías nuevas en `DOC_CATEGORIES` (Visados 🛂, Entradas 🎟️, Salud 💉); tarjetas ordenadas por categoría y nombre; las sugeridas (`SUGGESTED_DOCS`, con `match`) desaparecen en cuanto hay un documento de ese tipo (con los 9 cargados quedan: seguro, billetes y hoteles).
- **`tools/enlace_documentos.py`** (nuevo, **fuera de git** por `.gitignore`): en el PC con Drive para escritorio, lee una copia de su base de datos (`%LOCALAPPDATA%\Google\DriveFS\…\metadata_sqlite_db`), recorre «DOCUMENTOS VIAJE», pone la categoría según la subcarpeta y genera el enlace y una página con el QR en `%TEMP%\viajes_enlace_documentos\`. **Al subir documentos nuevos: ejecutarlo de nuevo y volver a abrir el enlace en cada móvil** (actualiza sin duplicar).
- **Pendiente fuera de la app:** que María pueda abrir esos archivos desde su móvil (compartírselos con su cuenta de Google, si la empresa deja compartir fuera; si no, copia en su Drive personal) y marcarlos «Disponible sin conexión» en la app de Drive de cada móvil.

Versiones tras la 2ª parte: `app.js?v=200`, `guia.js?v=7` (el resto igual).

### 3ª parte (29-oct) — «Dinero y tarjetas» con nombres de bancos y comisiones

Marcos vio Info y le gustó, pero cambió de idea con las tarjetas: «háblame directamente poniendo nombres y dime las comisiones que tiene cada una por sacar dinero, hacer compras… Revolut, Trade Republic, Openbank y Bankinter; dime también claramente qué bancos no cobran comisión y cuáles sí». (Son tarifas públicas de cada banco; sin números de tarjeta ni datos personales.)
- **Tema «Dinero y tarjetas» rehecho** (`TRIP_GUIDE`, `guia.js`): orden de uso (1. Trade Republic, 2. Revolut, 3. Openbank, 4. Bankinter crédito, nunca para sacar); **tabla de comisiones** pagar / sacar de cada una, en verde lo gratis y en naranja lo que cuesta (Trade Republic 0 % y 0 € desde 100 €, 1 € por debajo; Revolut Standard 0 % entre semana hasta 1.000 €/mes, 1 % en fin de semana y por encima, retiradas gratis hasta 200 € o 5 al mes y luego 2 %, mín. 1 €; Openbank 3 % y 4,5 %, mín. 3 €; Bankinter 3 % y 4 %, mín. 3 €, + 3 %, salvo exención del contrato); ejemplos de 200 € y 100 €; **cajeros que no cobran y que sí**, por país (Vietnam: ✅ Shinhan —oficial— y VPBank; ⚠️ ACB y Eximbank; ❌ TPBank, BIDV, Vietcombank, Agribank, Techcombank. Camboya: ✅ Shinhan —según viajeros, confirmar allí—; ❌ Mékong, PPCBank —5 $, oficial—, ABA, ACLEDA, Canadia, BRED); Grab 4 %; qué comprobar antes de salir en cada banco. Fuentes: las páginas oficiales de los cuatro bancos, Shinhan, PPCBank, Grab y las comparativas no oficiales.
- Estilos `.g-table`, `.g-free`, `.g-cost` (claro y oscuro). Medido a 375 px: la tabla ocupa 295 px sin desbordar; contraste ≥ 7:1 en los dos temas.
- Las dos notas de pago con el móvil (días 7 y 10) vuelven a decir «vincular la Revolut», como en el documento de María.
- Versiones: `styles.css?v=116`, `guia.js?v=8` (el resto igual: `app.js?v=200`, `data.js?v=93`, `DATA_VERSION` 92).

### 4ª parte (29-oct) — Publicado y documentos nuevos

- **Publicado** con la aprobación de Marcos: `fbd1c7d` (avance rápido desde `10b1a62`). GitHub Pages tardó ~1 min; producción comprobada en el navegador (`app.js?v=200`, `styles.css?v=116`, `guia.js?v=8`, `data.js?v=93`; las 5 vistas y las tres secciones de Info sin errores; barra con «Info»).
- **Documentos nuevos** en `G:\Mi unidad\VARIOS\DOCUMENTOS VIAJE`: la póliza del seguro y 8 reservas de transporte. Renombrados con fecha y trayecto para que salgan en orden: `SEGURO DE VIAJE/Seguro de viaje (póliza)` y `TRANSPORTE/` `10 nov - Traslado aeropuerto de Siem Reap`, `13 nov - Bus nocturno Siem Reap - Phnom Penh`, `16 nov - Ferry Phnom Penh - Chau Doc`, `22 nov - Tren Da Nang - Hue`, `23 nov - Bus nocturno Hue - Tam Coc` (es un PNG), `26 nov - Bus Tam Coc - Cat Ba`, `27 nov - Excursión Lan Ha Bay`, `28 nov - Bus Cat Ba - Hanói`.
- `tools/enlace_documentos.py`: se salta `desktop.ini` y temporales (Drive para escritorio los crea en cada carpeta) y el QR pasa a 560 px (el enlace ya tiene ~2.000 caracteres). Nuevo enlace con **18 documentos**: probado en la web publicada (carga los 18, ordenados por tipo y los transportes por fecha) y borrado después del navegador de pruebas.
- Para ver el QR en el PC: configuración `qr-documentos` de `.claude/launch.json` (local, puerto 3003, sirve `%TEMP%\viajes_enlace_documentos`). Abrir la página como archivo no vale: se ve como imagen fija y no dibuja el QR.
- Siguen faltando en la carpeta: carnet de conducir de María, billetes de avión y reservas de hoteles.

---


## 2026-10-27 (PC del trabajo, 3ª parte) — Revisión del 9-oct rehecha y PUBLICACIÓN de todo lo pendiente

Pedido de Marcos: «quiero que publiques con la información que tienes, que revises todo para que no se quede nada y metas lo nuevo; si hacemos un pequeño cambio, lo haremos la semana que viene». La revisión del 9-oct del PC del trabajo (`app.js?v=195`, `styles.css?v=113`) no estaba en ningún PC (se perdió en el choque de MEGA del 9-oct), así que se rehízo **a partir de las descripciones de este HISTORIAL (9-oct, partes 1, 3 y 4)** sobre el `app.js?v=186` de casa, que ya traía los tipos de cambio automáticos del conversor (revisado: actualiza como mucho cada 12 h desde open.er-api.com, descarta valores a más de ±30 % del de respaldo y sin conexión usa los últimos guardados).

**Rehecho (parte 1, retoques pedidos por Marcos):** fuera el botón SOS (`index.html`, `openSOS`/`closeSOS`, CSS); el alojamiento de esta noche (o el siguiente si se duerme en un bus) pasa a Docs → emergencias (`tonightHotelHTML`); **reservas de Docs plegables** con `<details>` (cerradas, una línea con la próxima; abiertas, una fila por reserva con 🔒 si ya tiene localizador o ＋ si falta, que se despliega con horario, compañía, localizador, dirección y botones; «Ya pasadas (N)» al final; abierto/cerrado en `sessionStorage` `res-open`; al guardar un localizador se actualiza el 🔒 de su fila); **Inicio sin barra de título** (`setHeader(title, showBack, hide)`, `.app-header.is-hidden`); **botón del tema en la portada** (arriba a la derecha, círculo translúcido) y `toggleTheme` siempre claro ↔ oscuro (si coincide con el del móvil, vuelve a automático); **globo** arriba a la izquierda, mismo tamaño y altura (40 px, a 12 px de cada borde, medido); **frases de supervivencia de una en una** (100 % de ancho, `scroll-snap-stop: always`) con flechas ‹ › que dan la vuelta y contador «n / 19» (o «n / 18» en jemer).

**Rehecho (parte 3):** **💡 Consejos prácticos en Docs**, debajo de las reservas y plegados igual (`buildTipsHTML`, `TRAVEL_TIPS` de `guia.js`, `tips-open`); quitado el código muerto de la tarjeta rotatoria de Inicio (`TIP_SVG_ICONS`, `TIP_BOLD_HTML`, rotador; leía `trip.travelTips`, que nunca existió; ~11 KB menos); **sol y luna en SVG** en vez de emojis descentrados; **barra inferior nueva**: iconos de línea propios en SVG (casa, sol, calendario, mapa, carpeta), píldora de color detrás del activo (`--nav-pill`) en vez de la rayita, etiquetas a 11 px en Poppins, inactivas en `--text-xs` (5,0:1; antes `#8896a8`, 3,0:1).

**Rehecho (parte 4, fallos):** reloj con zonas horarias reales (`CLOCK_HOME`, `CLOCK_DEST`, `tzTime`, `tzOffset`; la etiqueta UTC±N sale sola); pestañas del día por `data-tab` (en los días 5, 6 y 30, sin «Qué comer», se cruzaban Mapa y Notas); `isOvernightTransport` (`overnight: true` o «Sleeper» en el texto): fin del aviso falso del 5-nov «Esta noche dormís en el bus» por el L99, y noches por país con la misma regla (16 en Vietnam, 6 en Camboya); consejos del tren (sentarse a la derecha, Da Nang 07:05 → Hue) y del bus nocturno (salen ya con la etiqueta «Bus nocturno»; fuera lo de «controles en la frontera», añadido lo de entrar descalzo); consejos del barco adaptados a la excursión de un día de Lan Ha; traslados en coche con la etiqueta «Traslado» (antes «car»); contraste: etiquetas de tipo de Transportes con texto normal (el color en el borde) y leyenda del mapa con texto normal (el color en borde y fondo); documentos de Docs con botón ⋯ (`docOptions`: cambiar enlace, cambiar nombre o borrar) y nombres escapados; `removedIds` al borrar artículos de serie de «Qué llevar» o «Previas» (no vuelven al actualizar los datos); avisos de Hoy con la fecha simulada al «viajar en el tiempo» antes del viaje; reloj de destino el 30-nov y después del viaje en Hanói (antes «Aeropuerto de Barcelona-El Prat»). **Además**, el orden del centro de reservas del 29-nov (el vuelo de la 01:45 salía antes que el de las 18:30), apuntado ayer.

**Rehecho (parte 4, mejoras):** tiempo con las medias marcadas «Media de noviembre · sin datos en vivo» y sin «💨 —km/h»; durante el viaje, primero la ciudad en la que se está (dentro de su zona, la de destino) y Santiago al final; conversor con el resultado legible debajo («150.000 ₫ = 5,19 €», agrupando también los miles de 4 cifras); botón «🗺️ Mi mapa de Google» en Mapa (abre `myMapsUrl` en modo visor); confirmación antes de borrar una nota escrita a mano. **No rehecho a propósito:** la limpieza de 190 clases de CSS sin uso (no se ve y es arriesgada a una semana del viaje).

**Probado** (servidor local, 375 px): las 5 vistas, las pestañas de Días y los 26 días × 5 pestañas en claro y oscuro sin errores, sin «undefined/NaN», sin desbordes a lo ancho ni imágenes rotas, y con la pestaña activa correcta; los avisos (5-nov sin bus; 13 y 23 con bus; 4-nov simulado con «Mañana vuelo Santiago»), el reloj simulando el 6-nov, el 30-nov y diciembre (Hanói), el orden del tiempo el 22-nov (Hue, Hoi An, Da Nang), el tema (oscuro guardado / claro = automático), las flechas y el contador de las frases (desplazamiento instantáneo: el panel de pruebas estaba oculto y no anima; por eso el contador se actualiza al pulsar, sin esperar al evento de scroll), el conversor, `removedIds` tras subir la versión de datos, el ⋯ de documentos y el enlace de My Maps. Contraste de todo lo nuevo ≥ 4,5:1 en los dos temas (medido sin transiciones). **Sin conexión:** con `tools/servidor_ruta_produccion.py`, la caché guarda `app.js?v=196`, `styles.css?v=114`, `data.js?v=92`, `guia.js?v=5` e `index.html`; con el servidor apagado se abren todas las vistas y el día 13.

Versiones: `styles.css?v=114`, `app.js?v=196` (por encima de las 113/195 de la revisión perdida), `data.js?v=92`, `guia.js?v=5`; `sw.js` sin cambios. Publicado junto con la documentación, `GUIA_MIGRACION_DESTINOS.md` y `03_HOJA_DE_RUTA/` (portada A4; revisada: sin datos personales).

**Publicación:** commit **`2d8555d`** (avance rápido desde `420c295`; 13 archivos) y **`91fc9f6`** (solo documentación, con el número del anterior). Antes del push: `check_imagenes.py` OK, `node --check` OK y ningún localizador ni token en el repo. GitHub Pages tardó unos minutos en desplegar (las dos publicaciones quedaron en cola). **Producción comprobada** después: sirve `styles.css?v=114`, `app.js?v=196`, `data.js?v=92` y `guia.js?v=5`; abierta en el navegador, las 5 vistas sin errores de consola, Inicio sin barra con el globo y el botón del tema, y sin SOS.

---


## 2026-10-27 (PC del trabajo) — 2º repaso del itinerario DEFINITIVO de María (22-oct, el impreso) contra la app

Marcos pidió volver a contrastar la app con el documento definitivo («ya lo hemos impreso»: lo que pone María manda, y lo nuevo hay que meterlo). Se leyó la copia de este PC: `Descargas\Imprimir\itinerario final V&C.odt` (440.702 bytes, 22-oct 13:30; misma fecha y tamaño que el que se leyó ayer en el PC de Mery). Al lado está su PDF. Igual que ayer, **no se copió al repo** (lleva los localizadores y la referencia del eVisa).

**Método:** texto del ODT extraído a la carpeta temporal de la sesión (1.450 líneas), volcado de `DEFAULT_DATA` y `HOTEL_INFO` con node, y lectura entera del documento día a día. Cada dato práctico (horarios, precios, direcciones, cómo llegar, paradas) se buscó con grep en `data.js`, **también en las descripciones de las fichas**, que el volcado no incluía.

**Resultado:** la app ya recogía casi todo, muchas veces dentro de la descripción de la ficha. Cambios aplicados (`DATA_VERSION` 90 → **91**, `data.js?v=92`, `guia.js?v=5`; `guia.js` salta la `v=4` porque es la que llevaba la revisión del 9-oct del trabajo):
1. **Bus 86 en Hanói: es lo que María cambió de verdad en la versión final.**
   - **7-nov, del aeropuerto al hotel:** bajarse en la parada del **Hotel Meliá (44 Lý Thường Kiệt)**, andar al norte por Phố Quán Sứ ~350 m, izquierda en Hàng Bông ~250 m hasta el nº 182, y por el pasillo estrecho ~15 m hasta el patio del Secret Garden. Antes ponía: última parada (Estación de tren) y subir por Lê Duẩn. Cambiado en el transporte y en las notas del día.
   - **10-nov, al aeropuerto:** parada del **nº 94 de Lý Thường Kiệt (frente al Ministerio de Trabajo)**, andando al sur por Quán Sứ dos manzanas. Antes: enfrente de la Estación de tren.
2. **Sleeper bus Hue→Tam Coc:** hora `22:30–07:15 (+1) · 9h 15min` (antes «22:30 → llegada a primera hora (~9h)»). «Ahora/Siguiente» lo da en curso hasta las 07:15 del 24 (comprobado con `dayEvents`). Resumen del 24: «Llegada en el bus nocturno a las 07:15». En los detalles, «confirmado por correo» pasa a «comprobar que llegó el correo con el billete definitivo» (es lo que pide María y la tarea `pre3c`). **`type` y `to` sin tocar**, para no perder el localizador guardado en cada móvil (`bookingRefs`, clave fecha|tipo|destino).
3. **Ficha nueva «Kampong Khleang, pueblo del Tonlé Sap (opcional)»**, día 13 (13.1063878, 104.1263131: el pueblo en OSM, vía Photon). María lo pone en «Otras cosas que ver en Siem Reap»; antes solo salía en las notas. Sin foto: añadida a `tools/sin_foto.txt`. Notas del día 13 actualizadas.
4. **Detalles añadidos:** Museo de Minas (abre de 7:30 a 17:30, ~7 km al sur de Banteay Srei); e-bikes (correo alternativo y otras dos tiendas para comparar); Cai Rang (recorrido de 3-4 h, a menudo con parada en una fábrica de fideos); clases de cocina (en el documento final **María marca con ✅ la opción 1**: Thuận Tình, 08:30-11:30, 35 €); Bai Dinh (ascensor de la Torre Bao Thien, 50.000 VND); Ngu Lam Peak (QH Green Bus: 30.000 VND, 25-30 min, pedir en recepción a qué hora pasa el primero y enseñar «Vườn Quốc Gia Cát Bà»); Hospital Cave (tres plantas, quirófanos y sala de cine); Shenzhen (una frase que explica por qué la app no sigue el permiso de tránsito de 24 h de la hoja impresa).
5. **Listas:** «Pasaportes» con validez mínima hasta mayo de 2027 y 2-3 páginas libres; la tarea del seguro con IATI/Mondo/Chapka y la póliza impresa con el nº de asistencia 24 h.
6. **`guia.js`, ficha del Oversleep (`HOTEL_INFO`):** seguía diciendo «la salida (27 o 28-nov) depende de…» (ayer no se tocó `guia.js`). Ahora: dos noches, salida el 28-nov.

**Diferencias que se dejan como están (lo de la app es más correcto):** Shenzhen sin visado (exención de 30 días para españoles hasta el 31-dic-2026, comprobado el 6-oct); Beng Mealea incluido en el pase de Angkor (el propio documento se contradice: «incluido» en la ficha del templo y «10 $» en los consejos del día 11); en la parte detallada de Cat Ba el documento aún dice «escoger crucero de 2d/1n o excursión de 1 día», pero el resumen ya da la excursión reservada.

**Comprobado:** `data.js` y `guia.js` cargan sin errores con node (26 días, 12 hoteles). `py -3 tools/check_imagenes.py` → **OK** (233 fichas, 207 con foto, 26 sin foto declarada). En el navegador (localhost:3000) se cargan `data.js?v=92` y `guia.js?v=5`, la versión de datos 91 entra en localStorage, no hay errores en la consola y la ficha nueva sale en Lugares del día 13 con el icono neutro.

**De paso, lo que pedía el bloque 🔴 de COORDINACION:** este PC del trabajo tiene `app.js?v=186` **sin `CLOCK_HOME`** (archivo del 9-oct a las 20:42, el del PC de casa), y en `MEGA\Rubbish` no hay ningún `app.js`. **La revisión del 9-oct del trabajo (`app.js?v=195`, `styles.css?v=113`) tampoco está en este PC.** Queda una posibilidad: las versiones anteriores de `js/app.js` en la web de MEGA (clic derecho → Versiones). Si no está ahí, hay que rehacerla.

**Publicado (2ª parte del 27-oct), solo los datos, por petición de Marcos:** «publica solo los datos: data.js, guia.js, sin_foto.txt y sus versiones en index.html; app.js y styles.css se quedan como están en producción hasta resolver lo del 9-oct». Commit **`420c295`** (avance rápido desde `a777c49`) con 4 archivos: `js/data.js`, `js/guia.js`, `tools/sin_foto.txt` e `index.html`. Para no subir `app.js?v=186`/`styles.css?v=101`, el `index.html` del commit se hizo a partir del de producción cambiando solo `data.js?v=90 → 92` y `guia.js?v=3 → 5` (preparado con `git hash-object` + `git update-index`, sin tocar el archivo de la carpeta). Con esto suben también lo del 26-oct (que no se había publicado), `TRAVEL_TIPS` en `guia.js` y el arreglo de `removedIds` en `mergeUserState` del 9-oct: los dos últimos no hacen nada con `app.js?v=185`, pero así quedan guardados en git.
- **Probado antes del push:** copia exacta del commit (`git checkout-index` a la carpeta temporal) servida en local con `app.js?v=185` y `styles.css?v=100`: Inicio, Hoy, Días, Mapa, Docs y las 4 pestañas de los 26 días sin errores ni textos «undefined/NaN»; en el centro de reservas de Docs salen la excursión de Lan Ha (tipo `boat`, con su «🔒 Añadir localizador») y el sleeper de las 07:15. Simulada la actualización de un móvil con `DATA_VERSION` 89: conserva localizadores, favoritos, casillas, tareas y notas, y aplica los textos nuevos. `check_imagenes.py` → OK.

---


## 2026-10-26 (PC de Mery, carpeta de MEGA sin git) — Contraste con el itinerario DEFINITIVO de María (versión del 22-oct, la impresa)

Marcos trajo `itinerario final V&C (1).odt` (Descargas, 440 KB, modificado el **22-oct-2026**, impreso el 17-oct; 74 páginas, 35.429 palabras) y pidió repasar la app contra él: «este es el documento maestro». El `.odt` se leyó desde Descargas y **no se copió al repo** (lleva los localizadores de las reservas y el repo es público).

**Método:** extracción del texto del ODT a la carpeta temporal de la sesión, volcado de los 26 días de `DEFAULT_DATA` desde el navegador y comparación día a día (lugares, transportes, hoteles, horarios y precios), más un barrido por palabras clave de todo lo que el documento añade.

**Resultado del contraste: la app ya estaba muy al día.** Coinciden los 26 días, los 10 transportes con reserva, los 12 alojamientos con sus fechas, y casi todos los datos prácticos (precios, horarios, buses locales, frases para enseñar al conductor, el timo del parking de Hang Mua, el cierre temporal del Canon Fort, el Festival del Agua que no coincide con las fechas…). Lo que sí había cambiado o faltaba:

**Cambios aplicados a `js/data.js` (DATA_VERSION 89 → 90, `data.js?v=90` → `?v=91` en index.html)**
1. **Lan Ha Bay: la duda que llevaba abierta desde el 5-oct está resuelta.** María ya lo reservó: **excursión de 1 día, el 27-nov — SERENITY BOUTIQUE CRUISE (Lan Ha Bay / Ha Long Bay), contratada a través de Catba Outdoors, 09:00-17:00 aprox., salida del puerto de Beo y recogida en el hotel.** La ficha pasa de «crucero 2d/1n o excursión de 1 día (por decidir)» a la excursión reservada, con el programa del día; se quitó el programa del crucero 2D/1N. Añadido un transporte con reserva (`type: 'boat'`, `ref: true`, `km: 0`) para que salga en el centro de reservas de Docs con su «🔒 Añadir localizador» — **el localizador NO va en el repo**, se apunta en cada móvil.
2. **Salida de The Oversleep (Cat Ba) confirmada el 28-nov** (era «27 o 28, por confirmar»). En Docs ya figura como 2 noches.
3. **Traslado del aeropuerto de Da Nang a Hoi An: RESERVADO con el propio hotel (Villa Soleil) por 330.000 VND, en efectivo en el hotel.** Las tres opciones que había (miniván, bus 02, Grab) quedan como plan B.
4. **Tres lugares del documento que no estaban en la app** (sin foto, icono neutro, añadidos a `tools/sin_foto.txt`):
   - **Thung Nham (jardín de aves)**, 24-nov — 20.2169247, 105.8932752. ~8 €, 2-4 h, 7-10 km de Tam Coc, mejor a última hora de la tarde.
   - **Reserva Natural de Van Long**, 25-nov — 20.3858631, 105.8605764. ~5 €, barca de 1-1,5 h, 30-40 km, langur de Delacour.
   - **Trà Quế (pueblo agrícola tradicional)**, 20-nov — 15.902179, 108.3377346. Best Tourism Village de ONU Turismo 2024; estaba solo citado de pasada dentro de la ruta a An Bang.
   Coordenadas sacadas de Photon/OSM, como el resto de los pines.
5. **Tareas:** la de «decidir Lan Ha» pasa a «apuntar el localizador en cada móvil»; la del eVisa de Camboya se marca como **ya tramitada** (queda imprimir 2 copias por persona); nueva tarea para **revisar el correo del billete definitivo de Trip del sleeper bus Hue→Tam Coc**, que María pide confirmar este mes.

**Comprobado:** `py -3 tools/check_imagenes.py` → **OK** (232 fichas, 207 con foto, 25 sin foto declarada). Barrido en el navegador de los días 20, 24, 25, 26 y 27 y del centro de reservas: todo pinta bien y la excursión de Lan Ha aparece con su campo de localizador.

**Detectado y NO tocado (ver CONTINUIDAD):** esta copia de MEGA tiene `app.js?v=186` / `styles.css?v=101` (lo del PC de casa del 9-oct), producción sigue en `v185`/`v100` (6-oct) y **la revisión del 9-oct del PC del trabajo (`v195`/`v113`, 11 fallos corregidos) no está ni aquí ni publicada**. Por eso esta sesión solo tocó `js/data.js`, `index.html` (una línea) y `tools/sin_foto.txt`: la superficie mínima para que sea fácil de fusionar. Tampoco se arregló el orden del centro de reservas del 29-nov (el vuelo de madrugada Shenzhen→Barcelona sale antes que el Hanói→Shenzhen de las 18:30), porque está en `app.js`.

---


## 2026-10-09 (PC del trabajo, 4ª parte) — Revisión profunda: 11 fallos corregidos y 6 mejoras (SIN PUBLICAR)

Pedido de Marcos: «haz una revisión profunda para encontrar fallos o posibles mejoras; lo que puedas arreglar, arréglalo».

**Fallos corregidos**
1. **Reloj de Santiago una hora atrasado** hasta el 25-oct: tenía UTC+1 fijo y España está en horario de verano (UTC+2). Ahora usa zonas horarias reales (`Intl`, `Europe/Madrid` y `Asia/Ho_Chi_Minh`: `CLOCK_HOME`, `CLOCK_DEST`, `tzTime`, `tzOffset`) y la etiqueta UTC±N se calcula sola; el cambio de hora va solo.
2. **Pestañas del día cruzadas** en los días sin «Qué comer» (5, 6 y 30-nov): al pulsar «Mapa» se marcaba «Notas», y al pulsar «Notas» no se marcaba ninguna (se activaban por posición). Ahora por nombre (`data-tab`).
3. **Aviso falso el 5-nov: «Esta noche dormís en el bus»** por el bus L99 del aeropuerto al hotel (su texto dice «si el vuelo se retrasa, bus nocturno N19»). Nueva función `isOvernightTransport`: `overnight: true` en data.js o «Sleeper» en el texto (los dos sleeper reales lo llevan). También afecta a las noches por país.
4. **Consejos del tren equivocados** (eran de la ruta antigua): «asientos a la izquierda» y «el tren HD3 sale de Hue a las 14:05». Vuestro tren va de Da Nang a Hue a las 07:05: sentarse a la **derecha** (lado del mar) para ver el paso de Hai Van.
5. **Los consejos del bus nocturno nunca salían** en Días › Transportes (los sleeper son tipo `bus`): ahora salen, con la etiqueta «Bus nocturno». Repasados (quitado lo de «controles en la frontera», ninguno cruza frontera; añadido lo de entrar descalzos).
6. **Traslados en coche con la etiqueta «car»** (en inglés) en Transportes → «Traslado».
7. **Contraste:** etiquetas de tipo de Transportes en oscuro (1,3-3:1, «Vuelos» azul marino sobre oscuro) y leyenda del mapa en claro (Mercados 2,0:1, Playas 2,2:1…) → ≥ 4,5:1 (texto normal; el color va en el borde/fondo).
8. **Documentos de Docs:** una vez añadidos no se podían borrar ni corregir un enlace mal pegado, y el nombre no se escapaba. Nuevo botón ⋯ (`docOptions`): cambiar enlace, cambiar nombre o borrar.
9. **Equipaje y previas:** lo que se borraba de las listas de serie volvía en la siguiente actualización de datos. Ahora se apunta (`tripNotes.removedIds`) y `mergeUserState` lo respeta.
10. **«Viajar en el tiempo» antes del viaje** (p. ej. al 4-nov): los avisos usaban la fecha real y no salía «Mañana vuelo Santiago → Barcelona».
11. **Reloj de destino el 30-nov y después del viaje:** ponía «Aeropuerto de Barcelona-El Prat» con la hora de Vietnam → ahora la última ciudad del destino (Hanói).

**Mejoras**
- **Tiempo sin datos en vivo:** se avisa con «Media de noviembre · sin datos en vivo» (antes las medias parecían el tiempo real) y desaparece el «💨 —km/h».
- **Durante el viaje el tiempo empieza por la ciudad en la que se está** y Santiago va al final (antes y después del viaje, Santiago primero).
- **Conversor legible:** debajo, el resultado con separador de miles («150.000 ₫ = 5,07 €»); los campos numéricos no admiten puntos y con los dong costaba contar ceros.
- **Botón «🗺️ Mi mapa de Google»** en Mapa: abre el My Maps del viaje (`myMapsUrl`, que no se usaba en ningún sitio desde que se quitó su pestaña).
- **Notas:** se pide confirmación antes de borrar una nota escrita a mano.
- **Limpieza de CSS:** 190 clases de diseños antiguos sin uso (275 selectores, ~690 líneas, el 23 % del archivo) y 38 comentarios de secciones vacías. Comprobado con una «huella» del estilo calculado de cada elemento en 46 combinaciones de pantalla y tema antes y después: idéntica (salvo el ruido normal de fotos cargando y segundos de la cuenta atrás).

**Comprobado sin fallos:** coherencia de datos (bloques ↔ colores/zonas/cultura, hoteles ↔ fichas, ciudades ↔ textos y fotos, fotos existentes, coordenadas dentro del país, horas y km de cada transporte, ningún localizador en el repo); los 26 días con todas sus pestañas en claro y oscuro (sin errores, sin «undefined», sin imágenes rotas, sin desbordes); avisos de cada día; «Momentos destacados» de la cuenta atrás coinciden con el itinerario; Inicio con fechas simuladas (en Camboya el conversor pasa a rieles y las frases a jemer); botones con nombre accesible; `check_imagenes.py` OK; **modo sin conexión** con `tools/servidor_ruta_produccion.py` y el servidor apagado: todo abre, 192 fotos guardadas y los 145 pines del mapa.

Versiones: `styles.css?v=113`, `app.js?v=195`, `data.js?v=91` (solo código de `mergeUserState`; `DATA_VERSION` sigue en 89), `guia.js?v=4`.

## 2026-10-09 (PC del trabajo, 3ª parte) — Consejos prácticos en Docs, barra inferior nueva, icono del tema centrado (SIN PUBLICAR)

Pedidos de Marcos mirando la copia local: «mete lo de Consejos del viaje» (en Docs), «la luna y el sol están un poco descentrados respecto al círculo» y «los iconos de ahí abajo los veo un poco cutres, así como el texto; algo más moderno, más vistoso».

- **💡 Consejos prácticos en Docs**, justo debajo de las reservas y plegados igual (una línea cerrados; se recuerda si estaban abiertos con `sessionStorage` `tips-open`). 11 consejos en `js/guia.js` (`TRAVEL_TIPS`, nuevo): clima, dinero, internet y SIM, moverse por la ciudad, comida, salud, vacunas, templos, enchufes, fotos y regatear. **Textos repasados:** el antiguo decía que noviembre es estación seca en el centro (es su mes más lluvioso, la propia app lo dice en el tiempo); fuera precios de SIM sin comprobar; añadidos dengue/repelente, dólares en buen estado, PassApp y Xanh SM, VPN para la escala, normas de templos y drones; el de visados no se pasa (ya está entero en «Visados»).
- **Código muerto quitado de `app.js`:** la tarjeta rotatoria de consejos de Inicio, `TIP_SVG_ICONS`, `TIP_BOLD_HTML` y su temporizador (leían `trip.travelTips`, que nunca existió; además llamaba a una función `loadTipPhoto` que no existe). Los estilos `.tip-rotator*` se quedan para la limpieza general de CSS (pendiente de que Marcos la pida).
- **Botón ☀️/🌙:** el emoji se dibujaba algo descentrado dentro del círculo (cada sistema lo coloca a su manera). Ahora son dos iconos SVG (sol y luna amarillos) centrados exactos; comprobado ampliado ×6 en los dos temas.
- **Barra inferior rediseñada:** iconos de línea propios en SVG (casa, sol, calendario, mapa, carpeta), iguales en todos los móviles, en lugar de emojis; la pestaña activa lleva una «píldora» de color detrás del icono (`--nav-pill`, azul suave en claro y en oscuro) en vez de la rayita de arriba; etiquetas a 11 px en **Poppins** (los botones no heredaban la fuente y salían en Arial). En el tema claro las etiquetas inactivas pasan de `#8896a8` (3,0:1) a `--text-xs` (5,0:1).
- **Probado** a 375 px en claro y oscuro: las 5 vistas sin errores; contraste ≥ 4,5:1 de los consejos (65 textos) y de la barra.
- Versiones: `styles.css?v=106`, `app.js?v=189`, `guia.js?v=4` (`data.js` y `sw.js` sin cambios).

## 2026-10-09 (PC del trabajo, 2ª parte) — Guía de migración a otros destinos (v1.0)

Pedido de Marcos: definir un sistema para reutilizar la app (estructura, código y reglas) en futuros viajes, sustituyendo todo el contenido de Vietnam y Camboya, como guía para Claude u otra IA.

- **Nuevo `01_ESPECIFICACIONES/GUIA_MIGRACION_DESTINOS.md`:** tres capas (motor / identidad / contenido), opciones para que convivan el viaje nuevo y el anterior (recomendada: repo nuevo por viaje y etiqueta de git del terminado), inventario completo de lo que hay que sustituir (`data.js`, `guia.js`, ~25 tablas y textos dentro de `app.js`, estilos, plataforma, imágenes y documentación), contrato del contenido (claves que enlazan: `block`, `city`, `hotel.name`, `country`, formatos de horas y transportes), procedimiento en 10 pasos con lista de comprobación y plan en 4 fases para completar la separación.
- **Hallazgo importante (riesgo futuro, no afecta hoy):** todas las apps de `marcospenas.github.io` comparten origen. Las claves de `localStorage` (`viajes_db`, `theme`, `precache-stamp`) y las cachés del service worker no llevan prefijo, y `sw.js` al activarse borra todas las cachés que no son suyas. Una segunda app publicada ahí (aunque fuera de prueba) pisaría los datos del móvil y borraría el modo sin conexión de la de Vietnam. Recogido como «regla crítica» en la guía y como parte de la Fase 2. Mientras tanto: no publicar otra app con este service worker en ese dominio.
- **Hallazgo:** la tarjeta de consejos rotatorios de Inicio nunca se ha mostrado: el código (`TIP_BOLD_HTML`, `TIP_SVG_ICONS`, 12 consejos de dinero, SIM, enchufes, visados…) lee `trip.travelTips`, que no existe en `data.js` (ni en el historial de git). Pendiente de que Marcos decida si se activa.
- `CLAUDE.md` y la Memoria Maestra enlazan la guía; regla nueva: el contenido nuevo del destino va en `data.js`/`guia.js`, no en `app.js`.
- Sin cambios de código.

## 2026-10-09 (PC del trabajo) — Fuera el SOS, reservas plegables, Inicio sin barra repetida y frases sin cortar (SIN PUBLICAR)

Pedido de Marcos, mirando la app en el móvil: «quita el botón ese de SOS, deja solo en la parte de Docs eso», «no me gusta que en Inicio salgan las tarjetas cortadas a la mitad», «en Docs, reservas del viaje que sea desplegable, que no ocupe tanto» y «ese espacio arriba es muy repetitivo: pone Vietnam y Camboya y unos píxeles más abajo lo mismo; lo de elegir el tema claro u oscuro no sobra, pero habrá que integrarlo de otra forma».

- **Botón SOS quitado** de la cabecera (`index.html`, `openSOS`/`closeSOS`, CSS `.sos-btn` y `#sos-sheet-wrap`). Lo único que la hoja tenía y Docs no —el **alojamiento de esta noche** (o el siguiente si se duerme en un bus/avión) con «Cómo llegar» y «Llamar»— pasa a Docs → emergencias, entre la embajada y el seguro.
- **Reservas del viaje (Docs) plegables:** cerradas ocupan una línea («🎫 Reservas del viaje · 26 · Próxima: Jue, 5 nov · ✈️ Santiago → Barcelona»). Abiertas, una fila por reserva (fecha —HOY/MAÑANA resaltados—, trayecto u hotel, 🔒 si ya tiene localizador / ＋ si falta, o las noches) que a su vez se despliega para ver horario, localizador (añadir/copiar/cambiar), dirección y botones (Cómo llegar, Llamar, Ficha). Las pasadas, agrupadas en «Ya pasadas (N)». Se recuerda si estaba abierta mientras dure la sesión (`sessionStorage` `res-open`). Al guardar un localizador se actualiza también el 🔒 de la fila.
- **Inicio sin barra de título:** `setHeader(title, showBack, hide)`; en Inicio la barra se oculta (`.app-header.is-hidden`) y la portada empieza arriba del todo. En el resto de pantallas sigue igual (Hoy, Días, Mapa, Documentos, Día con su flecha).
- **Botón del tema** ☀️/🌙 en la esquina superior derecha de la portada de Inicio (círculo translúcido sobre la foto). Además, `toggleTheme()` tenía un tercer paso «auto» que, con el móvil en claro, no cambiaba nada a la vista (un toque de cada tres «no hacía nada»). Ahora alterna siempre claro ↔ oscuro; si lo elegido coincide con el tema del móvil, vuelve a «automático» (borra la preferencia guardada).
- **Frases de supervivencia:** antes cada tarjeta ocupaba el 78 % y asomaba la siguiente cortada. Ahora va una tarjeta entera cada vez (100 % de ancho, `scroll-snap-stop: always`), se pasa deslizando o con las flechas ‹ › (al llegar al final vuelve a la primera) y un contador «n / 19» (o «n / 18» en jemer). Era el único carrusel de Inicio que cortaba tarjetas (revisados todos los `overflow-x`).
- **Probado** a 375 px en claro y oscuro: las 5 vistas sin errores de consola; barra oculta solo en Inicio; botón del tema (claro → oscuro → claro, preferencia guardada/borrada bien); flechas, vuelta al principio y contador, también tras cambiar a jemer; reservas abiertas/cerradas, filas desplegables y bloque de alojamiento en emergencias; contraste ≥ 4,5:1 de todo lo nuevo en los dos temas; nada de SOS en ningún archivo.
- **Globo 🌏 de la portada** (después, a petición de Marcos): pasa a la esquina superior izquierda, a la misma altura y tamaño que el botón ☀️/🌙 de la derecha (los dos a 12 px del borde, centrados a la misma altura; medido en el navegador).
- Versiones: `styles.css?v=103`, `app.js?v=188` (`data.js`, `guia.js` y `sw.js` sin cambios).

## 2026-10-06 (PC de casa, noche) — Revisión profunda: «Ahora/Siguiente», tiempo en español, tareas y limpieza

Barrido completo a 375 px (todas las vistas, los 26 días con sus 5 pestañas): 0 errores, 0 imágenes rotas, 0 desbordes, 0 secciones vacías, 0 textos «undefined/NaN». Datos: todos los hoteles tienen ficha en `HOTEL_INFO`; todos los lugares tienen descripción, consejos y coordenadas; todos los transportes tienen hora y km. Probados a mano: notas, «Qué llevar», «Previas», localizadores (guardar y borrar), SOS, viajar en el tiempo, conversor y la fusión de datos al actualizar.

- **«Ahora / Siguiente» y avisos (`dayEvents`):** el 29-nov el vuelo Shenzhen→Barcelona de la 01:45 (que es la madrugada del 30) se ordenaba el primero del día, así que la «salida del hotel» salía a la 01:15 y a las 2:00 decía «Ahora: Shenzhen → Barcelona». Ahora un transporte que sale antes que el anterior del mismo día cuenta como de la madrugada siguiente («Madrugada del lun, 30 nov · 01:45»). «Ahora» usa la hora de llegada de cada trayecto (en el vuelo de 12 h del día 6, en el bus nocturno…) y, entre trayectos, dice dónde se está («📍 En Shenzhen» en la escala).
- **Tiempo en inglés** («Smoky haze» en Hanói): la petición a wttr.in no pedía español y ese código (149) ni se traduce ni tenía icono. Nueva tabla `WEATHER_ES` por código, `&lang=es` y icono para el 149.
- **Tareas con fecha** (`tasks` de data.js, solo alimentan los avisos de Hoy): «Comprar seguros» y «Solicitar eVisa Camboya» estaban el 7-nov (ya en Hanói) → 25-oct; «Informar al banco» el 29-nov (último día) → 1-nov; «Cambodia Digital Arrival Card» el 10-nov (día de llegada) → 8-nov.
- **«Previas»:** las 11 tareas empezaban por «✅» en el propio texto y parecían hechas aunque su casilla estuviera vacía → quitado.
- **Código muerto:** 10 funciones sin ninguna llamada (`docIcon`, `weatherWidget`, `closeAllMetroPopovers`, `toggleMetroPopover`, `_fmtLocal`, `swapFX`, `lugarThumbError`, `openDayInMaps`, `switchMapTab`, `promptMyMapsUrl`) borradas.
- Comprobado y sin cambios: localizadores de reservas fuera del repo (los 5 antiguos siguen en el historial de GitHub por decisión de Marcos); `mergeUserState` conserva los localizadores; el service worker incluye `guia.js`.
- **Sin poder verificar hoy:** la auditoría automática de contraste dio lecturas imposibles (1:1) porque el panel del navegador se ocultaba y la transición de entrada de cada vista no terminaba. Los colores no se han tocado hoy; repetirla con el panel visible.
- `DATA_VERSION` 89, `data.js?v=90`, `app.js?v=185`.

## 2026-10-06 (PC del trabajo, 4ª parte) — Mejoras pendientes: Ahora/Siguiente, avisos, reservas, SOS, sin conexión y fallo de fecha (SIN PUBLICAR)

Pedido de Marcos: «vete arreglando todo lo que puedas» de la lista de mejoras.

- **🔴 Fallo de fecha corregido:** `today()` usaba `toISOString()` (fecha UTC). En Vietnam y Camboya (UTC+7), de 00:00 a 07:00 la app creía que seguía siendo el día anterior (Hoy, estadísticas, todo). Ahora `isoLocal()` usa la fecha local del móvil. Regla nueva: nunca `toISOString()` para fechas.
- **«Ahora / Siguiente» en Hoy** (lo que Marcos llamó «la nº 1»): `dayEvents()` saca los momentos con hora de cada día (salida del hotel anterior —antes del primer transporte si sale antes—, transportes y entrada en el nuevo alojamiento); la tarjeta dice qué toca ahora y lo siguiente («Hoy · 15:10 · dentro de 1 h 13 min» o «Mañana · 10:30»), con botones de punto de salida (de «Salida: …» de los detalles o del aeropuerto), localizador y llamar al hotel.
- **Avisos de hoy y mañana** (Hoy, y antes del viaje cuando toca): salida del hotel, noche en bus, vuelo de mañana, frontera de mañana (Camboya: e-Visa y QR; Vietnam: QR; China: sin visado y VPN), madrugones (antes de las 9:00) y tareas previas con fecha de hoy/mañana.
- **Centro de reservas** arriba de Docs: los 14 transportes con reserva y los 12 alojamientos por fecha, con HOY/MAÑANA, localizador (copiar/cambiar) y, en hoteles, cómo llegar, llamar y ficha.
- **Botón SOS** en la cabecera (con un viaje abierto): emergencias y embajada del país en que se está (los dos antes del viaje), alojamiento de esta noche (o el siguiente si se duerme en un bus) con cómo llegar y llamar, y acceso a Documentos.
- **Indicador sin conexión** en Inicio: «✓ Lista para usar sin conexión · 192 fotos», «⏳ Preparando… N/192», «⏳ Fotos guardadas; falta guardar la app…» o «📴 Sin conexión: usando lo guardado». Se actualiza al terminar la precarga y al perder/recuperar la red.
- **Wikipedia sin conexión:** la precarga diaria guarda también los resúmenes de «Sobre <ciudad>» de todas las ciudades y su foto (probado: Cat Ba sale sin conexión aunque no se haya abierto ese día).
- **Service worker:** cada versión de un archivo se guardaba como copia aparte y nunca se borraban las viejas; ahora se borran al guardar la nueva. Caché del armazón `viajes-shell-v4` (al activarse borra la v3 acumulada).
- **Pines superpuestos** en el mapa general (Old Quarter de Hanói días 7 y 29; Old Quarter de Hoi An ×2): se separan ~25 m solo al dibujarlos.
- **«Sobre la ciudad» en traslados:** si el trayecto principal llega antes de las 14:00 (y no es nocturno) se muestra el destino: 22-nov Hue y 26-nov Cat Ba; el resto sigue con la de salida.
- **Zoom:** ya se puede ampliar con los dedos (fuera `maximum-scale`/`user-scalable=no`); campos de texto a 16 px para que iOS no amplíe solo.
- **Emojis compatibles:** 12 emojis recientes salían como un cuadrado en Windows 10 (en el móvil se ven): 🧭 → 📍 (Cómo llegar), 🛕 → ☸️ (templos del mapa) y 🏛️ (tarjeta del Imperio jemer), 🟢 → 📍, y en «Qué llevar» 🧣→👘, 🥿→👟, 🩴→👡, 🩱→👙, 🦟→🐛, 🩺→💉, 🧴→✋, 🧢→👒, 🧦→👣 (categorías intactas: 10/9/7/6/5). Comprobado con un script que mide en el navegador todos los emojis de la app.
- **Limpieza:** fuera `DISH_WIKI` (sin uso); `.claude/` sacado del repo y en `.gitignore` (configuración local de cada PC).
- **Memoria Maestra reescrita entera (v3.0):** la anterior era de septiembre (23 días, `imageMap.js`, token pendiente…).
- **Probado:** 26 días × todas las pestañas + Hoy simulado cada día + SOS cada día + todas las vistas: 0 errores, 0 imágenes rotas, 0 desbordes; contraste claro/oscuro de todo lo nuevo sin fallos; sin conexión con `tools/servidor_ruta_produccion.py`: todo funciona, Wikipedia incluida. `check_imagenes.py` OK y ningún localizador en el repo.
- Versiones: `data.js?v=88` (`DATA_VERSION` 87), `guia.js?v=3`, `app.js?v=179`, `styles.css?v=100`, SW `viajes-shell-v4`. **Publicado el 6-oct por la noche (`50dde1f`).**
- **Corrección tras publicar (detectada probando en producción):** en días sin nada con hora (p. ej. 19 y 20 en Hoi An), «Siguiente» decía «No queda nada con hora en el itinerario». Ahora busca el siguiente día con algo («Sáb, 21 nov · 08:30»). Comprobado en los 26 días. `app.js?v=180`.

## 2026-10-06 (PC del trabajo, 3ª parte) — Localizadores fuera del repo público y PUBLICACIÓN

- **Localizadores de reserva retirados del repo (decisión de Marcos):** el repo es público y con localizador + apellido se puede ver, cambiar o cancelar una reserva de avión (el apellido sale en el usuario de GitHub). Los 5 de vuelos y ferry llevaban publicados desde el 3-oct y se iban a añadir 5 de buses y tren. Quitados de `data.js` (detalles de transporte y resúmenes de los días 5, 6 y 30) y de este historial. Los 5 ya publicados siguen en el historial antiguo de GitHub (Marcos eligió no reescribirlo).
- **Localizador local por transporte:** los 14 transportes con reserva llevan `ref: true` en `data.js`; la app les pone «🔒 Añadir localizador» (resumen del día, pestaña Transportes y «Primer movimiento»), con «Copiar» y «Cambiar». Se guarda en `DB.bookingRefs` (localStorage, clave «fecha|tipo|destino»), nunca se publica, y `mergeUserState` lo conserva en cada actualización.
- **Migración:** al actualizarse, cada móvil recoge los localizadores que tenía escritos en los textos de la versión anterior y los guarda en local (probado simulando un móvil con los datos antiguos: se conservaron los 5). Los de buses y tren hay que apuntarlos a mano en cada móvil (no llegaron a publicarse).
- **`.gitignore`:** MEGA no sincroniza archivos que empiezan por punto, así que la copia de este PC estaba atrasada (le faltaba la excepción de `tools/check_imagenes.py`). Restaurada desde el repo + excepción para `tools/servidor_ruta_produccion.py`. `.claude/launch.json` no se commitea (configuración local de cada PC).
- **Publicado desde el PC del trabajo** (ver COORDINACION): un commit con todo el trabajo del 5-oct (llegado por MEGA desde casa) y del 6-oct. `DATA_VERSION` 86, `data.js?v=87`, `app.js?v=175`, `styles.css?v=98`, `guia.js?v=2`.

## 2026-10-06 (PC del trabajo, 2ª parte) — Traslados en coche, fichas de hotel reales y barrido final sin fallos

Pedido de Marcos: «los traslados en coche entre ciudades o similar cuentan en las estadísticas; la ficha de cada hotel ponla bien; todo en orden hasta que no existan fallos». **Esta vez sí se ha tocado `js/data.js`** (ver COORDINACION): `DATA_VERSION` 83 → 85.

- **Transportes / estadísticas:**
  - «Transportes» (Hoy › Progreso) ya no tiene 3 filas fijas: una por medio usado en el viaje — Vuelos 8, Trenes 1, Buses 9, Barcos 1, **Coche 4** (antes el coche no contaba y el ferry iba con los buses).
  - Traslados que solo estaban en las notas y ahora son transportes (cuentan en km y en la pestaña Transportes): 5-nov bus L99 aeropuerto → Viladecans; 7-nov Nội Bài → Old Quarter (Grab o bus 86); 10-nov bus 86 al aeropuerto y miniván reservada aeropuerto SAI → Siem Reap; 21-nov Hoi An → Da Nang (bus LK-02 o Grab; ese día no tenía ningún transporte); 29-nov Old Quarter → Nội Bài. El 6-nov el L99 salía de «Barcelona centro»: es del hotel de Viladecans. Total 23 trayectos, 27.295 km.
- **Alojamientos (`HOTEL_INFO` en `js/guia.js`, los 12 hoteles reales):** dirección, teléfono y coordenadas exactas sacadas de la ficha de Google Maps de cada uno; horarios de entrada/salida de Booking/Trip/Agoda; descripción con distancias medidas con coordenadas a los sitios del itinerario. Sin fotos (derechos; el repo es público): botón a las fotos y opiniones de Google Maps.
  - Ficha emergente nueva (Días › Alojamiento): mini mapa, fechas y noches de la estancia, dirección, teléfono pulsable, entrada/salida/desayuno, descripción, «Cómo llegar», «Fotos y opiniones», «Ver el día». La tabla vieja `HTL_INFO` (itinerario antiguo, no coincidía con ningún hotel) eliminada.
  - Resumen de cada día: dirección, teléfono, horarios, «Cómo llegar» y «Ficha del alojamiento» (antes sin dirección ni botón).
  - La pestaña Alojamiento **inventaba «Check-in 15:00 · Check-out 12:00»** cuando no sabía la hora: ahora los reales. Las tarjetas de la última noche de cada zona se recortaban a 40 px (el texto se salía): la columna crece lo necesario.
  - De Rivé tiene tres casas en la misma calle (9A, 10 y 20 Thủ Khoa Huân): se indica comprobar el número en la reserva.
- **Datos corregidos (`data.js`):**
  - Mausoleo de Ho Chi Minh: **abre por dentro el 8-nov** (mantenimiento 2026 del 4-sep al 2-nov, reabre el 3-nov; domingo 8:00-11:00). Fuentes: VTV, Tuổi Trẻ.
  - Escala en Shenzhen: con pasaporte español no hace falta visado ni el permiso de tránsito de 24 h (exención de 30 días prorrogada hasta el 31-dic-2026, gov.cn). También en el texto propio de la ficha «Sobre Aeropuerto de Shenzhen».
  - Wat Damnak: sede del Center for Khmer Studies (no de Cambodian Living Arts).
  - Pines exactos (Google Maps): pueblo de Viet Hai y Ba Trai Dao (tenían el punto del pueblo de Cat Ba), mercado de Tân An, isla de Thuận Tình (clases de cocina) y bloque A12 del Callejón Colectivo (ya estaba a 35 m). 145/145 lugares con coordenadas.
- **«Sobre <ciudad>»:** se ocultaba entera si Wikipedia no respondía (sin cobertura) aunque hubiera curiosidades y platos propios; Cat Ba no tiene artículo en español (ficha oculta los días 26-28 incluso con conexión); Hue mostraba una página de desambiguación; el 25-nov («Tam Coc / Ninh Binh») no encontraba nada; y el texto propio del 6-nov (Shenzhen) **no se había mostrado nunca** por un paréntesis en la clave. Todo corregido (`CITY_WIKI_ES`, `_cleanCityName`, `loadCitySummary`). El día 30 ya no muestra ficha de ciudad (es solo un enlace de vuelos).
- **Zonas:** descripciones de la Ruta que no cuadraban (Phnom Penh «despedida antes del vuelo de regreso», El Norte con Cat Ba y Ninh Binh, El Centro al revés, El Cierre «últimos días»). Fuera las claves viejas (Koh Rong, Camboya, Islas, Cierre) de `ZONE_META`, `BLOCK_ZONE`, `BLOCK_ZONE_COLORS` y `CITY_PHOTOS`.
- **Código y archivos sin uso retirados:** `WIKI_ARTICLES` (~375 líneas; desde las fotos congeladas del 3-oct ninguna ficha llegaba a consultarla, comprobado), `openHotelMaps`, 8 portadas de `img/places` sin ninguna referencia (movidas a `02_DESARROLLO/IMAGENES_ANTERIORES/places_retiradas_6oct/`, no borradas).
- **Banderas:** en Windows las banderas emoji salían como letras («VN», «KH»). `flagText()` detecta si el sistema las dibuja y solo si no las cambia por imágenes (en el móvil siguen siendo emoji, sin depender de la red).
- **Accesibilidad:** tarjetas de hotel y de ciudad navegables con teclado (`role="button"`, Intro), `aria-expanded`, botón de cerrar la ficha con nombre.
- **Prueba sin conexión por fin hecha en local:** `tools/servidor_ruta_produccion.py` sirve la app bajo `/viajes-marcos-mery/` como GitHub Pages (en `.claude/launch.json` como `viajes-ruta-produccion`). Resultado: el SW precarga el armazón (incluido `guia.js`) y las fotos; con el servidor parado la app abre y **515 fotos de los 26 días cargan sin ningún fallo**, igual que fichas de hotel, diccionario y tarjetas.
- **Barrido final:** los 26 días × todas las pestañas + «Hoy» simulado día a día + fichas de los 12 hoteles + todas las vistas: 0 errores de consola, 0 «undefined/null/NaN», 0 imágenes rotas, 0 desbordes. Contraste en claro y oscuro (lugares desplegados incluidos): 0 fallos (el único encontrado, el botón «Cómo llegar» de la ficha en oscuro, 3,3:1, corregido). `tools/check_imagenes.py` → OK.
- Versiones: `data.js?v=86` (`DATA_VERSION` 85), `guia.js?v=2`, `app.js?v=174`, `styles.css?v=97`.

## 2026-10-06 (PC del trabajo) — Pendientes 1-3 de la revisión general + revisión terminada

**Git (importante para el otro PC):** este PC estaba en `599f20a`, 9 commits por detrás de `origin/main`, con los archivos del 5-oct del PC de casa ya en disco por MEGA. NO se hizo el `git reset --hard origin/main` que pedían las notas antiguas (habría sobrescrito con versiones viejas todo el trabajo del 5-oct, y MEGA lo habría propagado a casa). Se hizo `git branch backup-work-6oct` + `git reset --mixed origin/main` (mueve el historial, no toca archivos). **No se ha hecho ningún commit en este PC**: los cambios de hoy quedan como modificaciones sin commitear y llegan a casa por MEGA, encima de sus commits locales del 5-oct.

- **Datos «perdidos» (pendiente 1):** `SURVIVAL_DICT`, `GASTRO_BY_BLOCK` y `CULTURE_CARDS` **no existieron nunca** en ningún commit (`git grep` en todo el historial y búsqueda en todo el proyecto, incluido `02_DESARROLLO`): las funciones se escribieron sin sus datos.
  - **Nuevo `js/guia.js`** (incluido en `index.html` y en `SHELL` de `sw.js`; aparte de `data.js` para no chocar con el trabajo sin publicar de casa):
    - `SURVIVAL_DICT`: 19 frases en vietnamita y 18 en jemer (escritura jemer + pronunciación para hispanohablantes). Jemer contrastado con bhasaly.com/khmer-phrases y lostplate.com.
    - `CULTURE_CARDS`: 2-4 tarjetas por bloque (El Norte, Angkor, Phnom Penh, Delta del Mekong, El Centro, Ninh Binh, Vuelta al Norte, El Cierre); Vuelos y Vuelta a casa sin tarjetas.
  - Diccionario (Inicio): botón «Vietnamita ⇄ / Jemer ⇄» para alternar (antes del viaje solo salía vietnamita), nota de uso por idioma, «Se dice: …», `lang` en la frase local, sin doble margen lateral (contenedor `#dict-box`).
  - Tarjetas culturales (Día › Resumen): título y texto se maquetaban como dos columnas (hermanos en un flex) → envueltos en `.culture-body`.
  - `GASTRO_BY_BLOCK` no se ha creado: la vista «Gastronomía» era **inalcanzable** (sin botón ni pestaña) y «Qué comer» de cada día ya cubre esa función con 84+ platos con foto → se borró como código muerto.
- **Mini mapa de cada lugar (pendiente 2):** `loadLugarMap(mapEl)` usa `data-lat/data-lng` de la ficha (las mismas coordenadas del mapa general) en vez de geocodificar el nombre con Nominatim. Las fichas sin coordenadas (platos) ya no llevan mini mapa. Comprobado: el del Mausoleo se centra en 21.03678, 105.83469.
- **Código muerto borrado (pendiente 3):** diseño «tnow» de `renderToday` (tras el `return`), `buildHotelTimelineHTML`, `buildGastroHTML`, `buildFoodViewHTML`, `renderFood`, `_fetchDishPhoto`, la carga de fotos de la pestaña `food` en `renderItinerary`, `isNightTransport`, `placeIcon`, `WEATHER_CITY_COORDS`; CSS `.tnow-*`, `.gastro-*`, `.food-view`, `.food-zone-*`. **Ojo:** `.food-card*`/`.food-list` SÍ se usan (pestaña «Qué comer»): se borraron por error y se restauraron en la misma sesión (comprobado con un cruce de las 420 clases usadas en JS contra el CSS). Se dejó `DISH_WIKI` (tabla de fotos de platos, ahora sin uso).
- **Revisión sin terminar del 5-oct, completada:**
  - Notas / Qué llevar / Previas: añadir, marcar y borrar funcionan y se guardan. **Qué llevar** salía como una sola lista «📦 Sin categoría» (los artículos de data.js no tienen `cat`): ahora `packCategory()` deduce la categoría del emoji inicial → 5 grupos fijos (Documentos y dinero 10, Ropa y calzado 9, Salud e higiene 7, Electrónica 6, Otros 5), siempre visibles para poder añadir en cualquiera.
  - **Portada — temporizadores acumulados:** los `setInterval` de foto de cabecera, tiempo, reloj y consejos nunca se cancelaban; tras volver a Inicio varias veces quedaban 2 fotos de cabecera activas a la vez y la pastilla del tiempo cambiaba a saltos. Ahora `homeInterval()` / `clearHomeTimers()` (se limpian en `renderView` y `renderTripDashboard`).
  - **Tiempo:** `WEATHER_DESTINATIONS` era la ruta antigua (Koh Rong, sin Chau Doc/Can Tho, bloques viejos) y Koh Rong salía en la pastilla rotatoria. Rehecho en el orden del viaje con `blocks` actuales; medias de noviembre corregidas (Hue, Da Nang y Hoi An en pico de lluvias, antes «Soleado»). Al llegar el dato real de la ciudad que se está mostrando se repinta al momento (antes había que esperar ~2,5 min a la vuelta completa).
  - **Conversor:** en Camboya cambiaba el tipo interno a rieles pero la etiqueta y la pestaña seguían en «₫ VND» (10 € → «46.300 ₫»). Ahora llama a `switchFXCurrency('KHR'|'VND')`. Probado simulando 12-nov y 19-nov.
  - Bandera del botón de idioma rota: `flagImg(…, 18)` pedía un tamaño que flagcdn no sirve → 20.
  - Viajar en el tiempo: 26 días, aviso de vista previa y salida correctos. «Qué comer»: 26 días revisados, sin fichas vacías.
  - Rendimiento: 9 portadas de `img/places` > 400 KB reducidas a ≤1400 px (8,1 MB → 3,6 MB; `japanese_covered_bridge.jpg` pesaba 3,1 MB). `img/fotos` ya estaba bien (media ~95 KB). `tools/check_imagenes.py` → OK.
  - Accesibilidad: `aria-label` en los «+» de notas/equipaje/tareas y en las casillas del conversor; `title`/`alt` con el nombre del sitio en los pines del mapa.
  - Ordenador: la barra inferior ocupaba todo el ancho con la app en una columna de 480 px → `max-width: 480px; margin: 0 auto` (sigue `position: fixed`). Favicon añadido (`img/icon-192.png`; antes 404).
  - Contraste de lo nuevo: todo ≥ 4,98:1 en claro y oscuro.
- **Detectado, sin tocar:** `HTL_INFO` (ficha emergente de cada hotel en Alojamiento) es del itinerario antiguo: ninguno de los 12 hoteles actuales encuentra foto ni descripción. Entradas viejas sin efecto visible (Koh Rong, «Camboya», «Islas») en `CITY_PHOTOS`, `BLOCK_ZONE_COLORS` y otras tablas. Modo offline sin probar (solo se puede en producción, en un móvil).
- Versiones: `app.js?v=168`, `styles.css?v=94`, `guia.js?v=1` (nuevo), `data.js` sin tocar (`?v=84`, `DATA_VERSION` 83).

## 2026-10-05 (PC de casa, 6ª parte) — Segundo repaso de María + revisión general de la app

- **Segundo repaso del anexo de María, por días** (script que compara cada línea solo con los días a los que se refiere; nombres propios y cifras): ~25 datos que faltaban; Beng Mealea ya no se contradice (60-70 km, incluido en el pase, 1h15 de visita); McCain fue derribado en **1967** (el documento dice 1971).
- **Revisión de la app** (todas las pantallas a 375 px, claro y oscuro, consola, imágenes, desbordes; sin errores ni desbordes):
  - Estadísticas de «Progreso del viaje»: km y transportes siempre a 0 (leían `window.TRIP_TRANSITS`, inexistente) → se calculan de los transportes de cada día con `km` aproximados en data.js (27.131 km en total). Zonas sin contar «Vuelos»/«Vuelta a casa» (`FLIGHT_BLOCKS`, 8 zonas). Noches por país según el país de destino y solo si se duerme en tierra (16 VN, 6 KH; antes 18/7).
  - **`AppData.mergeUserState`**: al subir `DATA_VERSION` se conservan favoritos/visitados, notas libres, casillas de equipaje/tareas, elementos añadidos por el usuario (id terminado en 13 cifras) y documentos. Antes se borraba todo en cada actualización.
  - Botones «🧭 Cómo llegar» (Google Maps con las coordenadas), «★ Favorito» y «✓ Visitado» en cada lugar desplegado (mismo estado que el mapa).
  - Mapa: el oscurecido seguía al sistema operativo y no al tema de la app (ahora CSS `html[data-theme="dark"] .leaflet-tile-pane`); el mapa general llega hasta la barra inferior (`dvh`).
  - Documentos → Emergencias: salía vacía (`window.EMERGENCY_DATA` no existía). Ahora usa `DB.contacts`/`DB.localEmergency`, con teléfonos pulsables. Datos de embajada corregidos con exteriores.gob.es.
  - Fichas sin descripción/consejos completadas (Wat Damnak, Pueblos rurales, mercados de Hoi An, último día con hora de salida al aeropuerto), traslado Da Nang→Hoi An con hora, «Lan Ha Bay en barco» (no «Crucero») en Hoy, hora del primer vuelo en Hoy, icono 🛣️ de km, pestañas del día en una línea.
  - Detectado y sin arreglar: ver CONTINUIDAD, bloque 000000 (datos perdidos de SURVIVAL_DICT / GASTRO_BY_BLOCK / CULTURE_CARDS, mini mapa por nombre, código muerto…).
  - Versiones: `DATA_VERSION` 83, `data.js?v=84`, `app.js?v=166`, `styles.css?v=92`.

## 2026-10-05 (PC de casa, 5ª parte) — Colores coherentes, contraste, enlace Hoy→Días y bloque «Vuelta a casa»

- **Una sola tabla de colores de zona** (`BLOCK_ZONE_COLORS` en `app.js`, con `color`, `lt` y `g` para degradados) y los helpers `zoneColor()` y `applyZoneColors()`. Ruta (`ZONE_META`, `ZONE_GRADIENTS`), Días (`BLOCK_ZONE`), Alojamiento (`HTL_ZONE_COLORS`), cabecera del día (`BLOCK_COLORS`), alojamiento antiguo (`ZONE_COLORS`/`ZONE_LABELS`) y Comida leen de ella. Antes había 8 tablas: Norte en tres verdes, Cierre en dos olivas, Vuelos gris o azul… Corregida también la etiqueta «Phnom Penh» que tenía El Cierre en `buildHotelTimelineHTML` (función sin uso).
- **Contraste** medido con un script en el navegador (todas las pantallas, claro y oscuro, antes y durante el viaje simulando el 19-nov; mínimo 4,5:1, o 3:1 en texto grande):
  - `--text-xs` en claro: `#8896a8` → `#647181` (3,0 → 5,0:1).
  - El texto en color de zona usa ahora `style="--zc:…;color:var(--zc)"` y dos reglas globales: en claro un 25 % más oscuro, en oscuro aclarado al 38 % (la regla que ya existía). Afecta a las fechas y flechas de Días/Transportes, al nombre e icono del hotel, a las etiquetas «N días»/«N noches» (ahora fondo tintado en vez de blanco sobre ocre) y al nombre del bloque activo en Ruta.
  - Fila de «hoy» en Días: tinte del 10 % del color de zona en vez del pastel fijo (en modo oscuro el pastel dejaba el texto ilegible).
  - «HOY»: texto oscuro sobre ámbar (blanco daba 2,2:1). Rojo del teléfono de emergencia y badges blancos sobre azul más legibles en oscuro. Bloques pasados en Ruta al 0,8 de opacidad (antes 0,52). Tarjetas «en tránsito» al 0,92. Fechas de días sin transporte en gris de etiqueta en vez de opacidad 0,38. Cabecera del día con texto blanco al 92-95 %.
  - Resultado: sin fallos antes del viaje. Durante el viaje solo las tarjetas de bloques ya pasados quedan en 3,5-4,5:1 (atenuadas a propósito).
- **Hoy → Días:** acceso «📅 Abrir este día en la pestaña Días» arriba en Hoy (durante el viaje). La flecha del día vuelve a Hoy si se abrió desde Hoy (`dayReturnView`) y la barra inferior marca la pestaña de origen (también al abrir un día desde Días, que antes no marcaba ninguna). Hoy ya no muestra flecha de volver.
- **Día 30 con bloque propio «Vuelta a casa»** (mismo gris que Vuelos): antes caía en el bloque «Vuelos» y aparecía arriba del todo en Días y Alojamiento, junto a los días 5 y 6. Foto de portada del día 30 (aeropuerto de Barcelona). `DATA_VERSION` 77, `app.js?v=159`, `styles.css?v=88`.

## 2026-10-05 (PC de casa, 4ª parte) — Respuestas de María, pase de Angkor y PINES DEL MAPA corregidos

- **Respuestas de María:** Villa Soleil del 18 al 21-nov (era una errata; ya no falta la noche del 20). El bus Chau Doc→Can Tho se compra allí. El correo de Trip del bus Hue→Tam Coc ya llegó, y el bus sale a las **22:30**. Hay que comprar los pases de Angkor (tarea añadida: 2 pases de 3 días, 62 $, en ticket.angkorenterprise.gov.kh).
- **Beng Mealea SÍ está incluido en el Angkor Pass** desde 2020 (comprobado en la web oficial y en guías de 2026; la web vende además una entrada suelta de 10 $ para quien va sin pase). Koh Ker: 15 $ según la web oficial.
- Botón «Ver todos los platos →» en Qué comer (antes «Ver restaurantes»).
- **Hoy vs Días:** durante el viaje, Hoy ya pinta `renderDay(hoy)` (la misma página que Días) más el progreso. El diseño «tnow» de `renderToday` es código antiguo inalcanzable (está después de un `return`). No hacía falta enlace.
- **PINES DEL MAPA:** se encontró que ~60 sitios tenían una coordenada copiada de otro sitio o de otra ciudad (el mercado de Chau Doc en Phnom Penh; el mercado nocturno de Hoi An en Can Tho; My Son en el casco de Hoi An; Angkor Wat, Ta Prohm, Bayon y Phare en el mismo punto; Ta Som al sur de Siem Reap; Dong Xuan a 15 km…). Se corrigieron con la coordenada de Wikipedia o de OpenStreetMap (búsqueda limitada a la zona), descartando a mano los resultados absurdos y comprobando la distancia de cada pin al centro de su ciudad. City of Ghosts con la coordenada que dio Marcos (16.360322, 107.712604). **Siguen aproximados** (en la zona correcta pero no exactos): Viet Hai, Ba Trai Dao, el mercado de Tan An, la isla de las clases de cocina y el Callejón Colectivo Cũ (puesto en la calle Tôn Thất Tùng). `DATA_VERSION` 76.

## 2026-10-05 (PC de casa, 3ª parte) — Repaso EXHAUSTIVO del documento de María, línea a línea

Petición de Marcos: «revisar ese documento de pe a pa y no dejar nada fuera». Método: script `cover.py` (en el scratchpad de la sesión) que marca cada línea del documento cuyas palabras clave o cifras no aparecen en la app, más una comparación a mano, sitio por sitio, del texto de María con la ficha de la app (Hanói, Siem Reap, Phnom Penh, Delta, Hoi An/Da Nang, Hue, Tam Coc, Cat Ba). `DATA_VERSION` 69, `data.js?v=69`, `app.js?v=151`.

- **Notas del día con párrafos** (`white-space: pre-line` en Días y Hoy; `

` dentro de las notas de `data.js`). Ojo: en `data.js` hay que escribir el `
` escapado, nunca un salto de línea real dentro de la cadena (rompe el JS — pasó en esta sesión y se corrigió).
- **Guías de llegada** (notas de los días 7, 10 y 18): dinero, apps de pago (LocalPay, Moreta/Fizen, Wise vía Alipay+; Bakong Tourists en Camboya), SIM (Viettel; Smart/Metfone), bus 86 y Grab, shuttle **reservado** de Siem Reap (15 €, 17:30, polo morado), traslados de Da Nang a Hoi An.
- **Siem Reap:** pase de Angkor (qué no incluye), alquiler de e-bikes con contactos, Tonlé Sap (Kompong Phluk/Khleang; evitar Chong Kneas), leyenda de Wat Preah Prom Rath y **18 lugares opcionales en el día 13** (Roluos, Kbal Spean, Ta Keo, Baksei Chamkrong, Kravan, Bei, Mebon Oriental, Thommanon, Chau Say Tevoda, Ta Prohm Kel, Krol Ko + Prasat Prei, Neak Pean, Srah Srang, artesanía, Preah Dak, ACCB), con 12 fotos nuevas de Wikipedia revisadas a ojo (`CREDITOS_FOTOS.md`) y 4 declaradas sin foto.
- **Hanói:** Night Market, The Note Coffee, Bún Chả Hương Liên, Café Giảng, Train Street (entrada y tramo sur), Mausoleo, marionetas, mercado mayorista de Long Bien, Phở Cuốn de Ngũ Xã.
- **Phnom Penh:** el Festival del Agua tal como lo describe María (día 15).
- **Delta:** Cai Rang (cómo contratar el bote), mercados nocturnos y tabernas de Can Tho, Vinh Te.
- **Hoi An / Da Nang:** los 22 monumentos del bono uno a uno, horarios de mercados, Quán Cao Lầu Thanh, Puente del Dragón, Marble Mountains (Tam Thai, Am Phu) y la Aldea de Frescos.
- **Ninh Binh / Cat Ba:** paradas de las rutas de Trang An, Cuc Phuong completo y los programas de la excursión y del crucero por Lan Ha.
- «Via Jet» → **VietJet**.
- **Lista de errores, contradicciones y cosas por decidir:** `01_ESPECIFICACIONES/REVISION_ITINERARIO_MARIA.md`.

## 2026-10-05 (PC de casa, 2ª parte) — Itinerario DEFINITIVO de María integrado

Marcos pasó la versión final del documento de María (`Downloads\itinerario final V&C (1).odt`). Se comparó con la versión anterior (diff de texto) y con `data.js` día a día. `DATA_VERSION` 65→66, `data.js?v=66`, `app.js?v=150`.

- **Vuelta a casa el 30-nov (nuevo día):** el viaje pasa a 26 días (5-30 nov). Día 29: vuelos Hanói→Shenzhen (18:30-21:20) y Shenzhen→Barcelona (01:45-08:55). Día 30 nuevo (bloque «Vuelos»): escala de 6h 15min y Barcelona→Santiago 15:10-17:05 (Vueling). `endDate` y subtítulo actualizados.
- **Hotel de Hoi An:** «Volar» → **Villa Soleil Hoi An** (con desayuno).
- **Desayuno incluido:** Secret Garden, Jungle Addition, Villa Soleil, Tam Coc Serenity y La Passion.
- **Localizadores y horarios nuevos:** Giant Ibis (terminales de salida y llegada), tren Da Nang→Hue (07:05-11:03), sleeper Hue→Tam Coc (falta el correo de confirmación de Trip), bus Tam Coc→Cat Ba, bus Cat Ba→Hanói (15:30-18:30). *(Los localizadores se retiraron del repo público el 6-oct-2026: ahora se guardan solo en cada móvil.)* Horarios corregidos de Barcelona→Shenzhen (11:35) y Shenzhen→Hanói (12:45). Bus Chau Doc→Can Tho marcado como SIN COMPRAR.
- **Visados:** con pasaporte español Vietnam NO pide visado (exención de 45 días): solo la Digital Arrival Card. Corregidos la nota del día 7, el equipaje, las tareas y la tarjeta «Visados» de Documentos (decía e-Visa de 25 USD). Camboya: e-Visa ~36 $ con 2 copias impresas + Cambodia Digital Arrival Card (arrival.gov.kh, 7 días antes).
- **Notas nuevas:** bus L99 del aeropuerto de Barcelona al hotel (día 5); escala en Shenzhen con permiso de tránsito y VPN Astrill/ZoogVPN (día 6); bus turístico y ticket combinado de las tumbas de Hue (día 23).
- **Datos prácticos de María en las fichas:** Chau Doc (Pez Basa, mercado, río Hậu, mausoleo, Montaña Sam con teleférico, Victoria Lodge, Tra Su), Can Tho (Ninh Kieu, Chùa Ông, Bình Thủy, Trúc Lâm), Marble Mountains desde Hoi An, Hue (Dong Ba, río Perfume, City of Ghosts a 35 km, Thanh Toan, Tu Duc, Minh Mang), barca de Tam Coc, ruta 3 de Trang An, y Cat Ba entero (Cat Co, Tung Thu, Sky Bar del Flamingo, **Cannon Fort temporalmente cerrado**, Ngu Lam a 120.000 VND con Trung Trang incluida, Hospital Cave, trekking de Viet Hai, comparativa entre la excursión de 1 día y el crucero 2D/1N).
- **Ficha nueva:** Tumba de Khai Dinh (día 23), con foto de Wikipedia (`img/fotos/tumba-de-khai-dinh.jpg`, anotada en `CREDITOS_FOTOS.md`).
- **Equipaje y tareas previas:** copias de los pasaportes, fotos de carné, póliza impresa, confirmación de Trip, carpeta de reservas sin conexión; quitada la compra del tren (ya está comprado) y las menciones a Koh Rong.
- `tools/check_imagenes.py` OK (213 fichas, 191 con foto). Probado en local: todas las vistas cargan sin errores.

## 2026-10-05 (PC de casa) — Paleta aprobada; Delta del Mekong y Ninh Binh con un solo color

- **Marcos da por buena la paleta del 3-oct tal cual** — no hay que seguir revisándola.
- **Delta del Mekong y Ninh Binh tenían un color distinto según la pantalla** (Ruta: verde mar / verde hoja; Días y Hoteles: azul `#1a90b8` / verde `#2d6a4f` / azul-verde `#1a6e8a`; `BLOCK_ZONE_COLORS`: turquesa de Islas / jade del Norte). Unificados en todo `js/app.js` con los colores de la Ruta: **Delta `#2e8b57`** (suave `#d6f0e0`) y **Ninh Binh `#4a7c3f`** (suave `#e0f0d8`). `app.js?v=149`. Anotado en `PALETA_COLORES.html`. Comprobado en local, sin errores en consola.

## 2026-10-03 (PC de casa, 4ª parte) — PUBLICADO + paleta sin violetas/rosas/terracotas + PALETA_COLORES.html

- **Publicado** en GitHub Pages (`origin/main` = `05e2559` al cerrar la publicación; ver `COORDINACION_SESIONES.md`). Comprobado en producción: `app.js?v=147`, `data.js?v=65`, `styles.css?v=83`, `sw.js` y las fotos nuevas responden 200.
- **`PALETA_COLORES.html`** (esta carpeta): referencia visual de la paleta en claro y oscuro (marca, fondos, texto, zonas, categorías, tarjeta de ejemplo). Se actualiza a mano cuando cambien los colores.
- **Decisión de Marcos (3-oct): no le gustan los violetas, los rosas ni los terracota/naranja** (Centro `#D4581A`, Camboya `#C1513A`); «el resto puede encajar» (jade del Norte, turquesa de Islas, rojo de monumentos, marrón de Phnom Penh, navy de la marca…). Sustituciones aplicadas en TODO `css/styles.css` y `js/app.js` (zonas, tarjetas de ruta, gradientes de círculos, hoteles, mapa, documentos, tips, tarjetas de Hoy, barra de progreso, categorías de ficha):
  - **Vietnam Centro:** terracota → **azul acero `#2f6fa3`** (suave `#dbe8f4`, fondo oscuro `#14263b`; degradados `#5593c4`/`#2a6496`). También el marrón `#8b4513` que usaba Días.
  - **Camboya/Angkor:** rojo-terracota → **ocre dorado `#b8861b`** (suave `#f6ebcf`; degradados `#d4a63a`/`#a8780f`).
  - **Cierre/regreso:** violeta → **verde oliva `#6b7f3a`** (suave `#e8edd6`, oscuro `#1f2512`; `#8aa04c`/`#55672d`). Afecta a la alerta «Hoy» (`tnow-*`) y a la tarjeta de transporte nocturno.
  - **Categorías de ficha sin foto:** café rosa → **marrón café `#8a6a4a`**; templo violeta → **ocre `#b8861b`**; resto/violeta por defecto → **gris pizarra `#5c6b7a`**; mapa (`PLACE_TYPE_META`): templos `#b8861b`, museos oliva `#55672d`.
  - **Tips de viaje** (gradientes): violeta → azul acero, ciruela → bronce, marrón-naranja → oliva. **Documentos:** `vuelos` rosa/violeta claro → verde agua `#e0f0ee`, `seguros`/`booking` rosa → arena `#f5ecd9`. Barra de progreso previa al viaje: `#60a5fa→#34d399`.
  - Verificado con un escáner de tono sobre `styles.css` y `app.js`: 0 violetas/rosas y solo quedan 3 marrones de texto de aviso (`#92400e`, `#b45309`). `styles.css?v=84`, `app.js?v=148`. **Estos cambios están solo en local (sin push) al cerrar esta sesión.**

---

## 2026-10-03 (PC de casa, 3ª parte) — "Que todos los items tengan imagen": +12 fotos de fichas, portadas de los 25 días, poda de img/places, IMAGE_MAP eliminado

Marcos pidió comprobar que **todos** los items tienen imagen. Resultado de la comprobación y de lo que se hizo:

- **Fichas (lugares/platos): 190 de 212 con foto** (antes 178). Segunda ronda de búsqueda en Wikimedia Commons (consultas en inglés y vietnamita, ~35 fichas, cada candidata revisada a ojo en hojas de contacto): **12 fotos nuevas verificadas** — Murales de Phùng Hưng (mural real de la calle, sustituye a la foto aleatoria de picsum), Phare The Cambodian Circus, Mercado Ruso (foto real del mercado), Bosque de Tra Su, Clases de Cocina (Hoi An), Nem Chua Yên Mạc, Rượu Kim Sơn, Trekking a Viet Hai (sendero del P.N. Cat Ba), Khmer Red Curry, Fruta y café flotante en Cai Rang (barca vendedora en Cai Rang), Bún Mắm Nêm, Hoành Thánh Chiên. Bug detectado a tiempo por el test: al guardar la del trekking se pisó el archivo que usaba Ba Trai Dao (bahía de Lan Ha) → ahora cada una tiene su archivo (`ba-trai-dao.jpg`).
- **22 fichas siguen sin foto, a propósito** (icono neutro de categoría): Café Phố Cổ, El Callejón Colectivo Cũ, Lotus Silk Farm, Lap Khmer, Lẩu Mắm, Khô Cá Lóc, Victoria Nui Sam Lodge, Cena ligera antes del bus nocturno, Cơm Gà Hội An, Bánh Đập, Mercado de Ba Le, Mercado de Tan An, Talleres Artesanales, Aldea de Frescos de Da Nang, Mercado nocturno Son Tra, Chè Huế, Bánh Ép, Vả Trộn, Cá Rô Tổng Trường, Bề Bề Rang Muối, Tu Hài Nướng, Comida casera en Viet Hai. No existe en Commons una imagen verificable de cada una (lo que aparece son platos distintos, retratos, mapas, etc.); regla de Marcos: mejor sin foto que una equivocada. Solución real: fotos propias de Marcos/María (ver `CONTINUIDAD.md`).
- **Portadas de día: 25/25 con foto** (antes 10/25 — los días de traslado "Hanói → Siem Reap", "Tam Coc / Ninh Binh"… salían como bloque de color). `renderDay` usa ahora la foto del destino (`cityKey`); añadidas Chau Doc, Can Tho, Tam Coc y los dos aeropuertos (`img/fotos/aeropuerto-*.jpg`).
- **Iconos de ruta:** "Vuelos" y "Delta del Mekong" apuntaban a archivos locales inexistentes y dependían de Wikipedia en vivo (no funcionaban offline) → ahora fotos locales fijas (`meta.photo`).
- **Poda de `img/places/`:** 208 → 19 archivos (148 MB → ~12 MB; `img/` entero 26 MB). Solo se conservan los que usa el código (portadas, hoteles, iconos de ruta). `js/imageMap.js` eliminado (index.html, sw.js y el bloque 1b de `loadWikiPhoto`). Recuperables desde git (`ee3efae` y anteriores) si hiciera falta alguno.
- **`tools/check_imagenes.py`** ampliado: comprueba además que toda imagen `img/places|fotos/...` citada en `app.js`/`data.js`/`index.html` existe, y que los archivos de `img/fotos/` usados solo por el código (portadas) no cuentan como huérfanos. Estado: OK (212 fichas · 190 con foto · 22 sin foto · 177 archivos).
- **Verificado en navegador:** 451 imágenes de ficha cargadas, 0 rotas; 25/25 portadas; 9/9 iconos de ruta locales; 0 respuestas 404 de recursos propios en todas las vistas (Inicio, Días, Hoy, Mapa, Docs, días 1-25 en Lugares/Qué comer).
- Versiones: `DATA_VERSION` 65, `data.js?v=65`, `app.js?v=144`. `CREDITOS_FOTOS.md` regenerado (177 archivos).
- **Arreglo visual (pestaña Días):** en modo oscuro la cabecera de cada bloque («Vuelos · 2 días») tenía el color del fondo de la página y la tarjeta parecía no cerrarse por arriba (redondeo raro). `.block-section > .block-section-header { background: transparent }` — ahora la cabecera comparte fondo con el cuerpo y la tarjeta se ve completa, en oscuro y en claro. Después, a petición de Marcos, **línea horizontal divisoria** bajo cada cabecera de bloque (`border-bottom: 1px solid var(--border)`). `styles.css?v=79`. (El alojamiento `.htl2-zone` no se toca: su cabecera no está dentro de `.block-section`.)
- **Franja lateral de color de los bloques (Días y Transportes):** estaba en la lista de días, no en la tarjeta entera, así que arrancaba de golpe bajo la cabecera. Movida a `.block-section` (`border-left:3px solid <color>66`, `app.js?v=145`): ahora recorre la tarjeta completa y sigue su redondeo.
- **Marcador de ficha sin foto rediseñado (a petición de Marcos: icono más grande y acorde a la estética):** baldosa con el **color de su categoría** (los mismos de los círculos: monumento rojo, café rosa, mercado naranja, templo violeta…) en degradado, con el icono blanco a 38 px (36 px en círculos). En claro, color suave; en oscuro, ese color muy mezclado con el fondo (`color-mix`) para que no deslumbre. Implementado con la variable CSS `--ph` puesta desde `lugarCardHtml`/`makeCircle` (`app.js?v=146`, `styles.css?v=80`). Sustituye a la regla anterior de «fondo gris + icono al 22 %».
- **Contraste del texto gris en modo oscuro (a petición de Marcos, empezó por las tarjetas de visado de Docs):** (1) las tarjetas `e-Visa Vietnam/Camboya` eran pastel claro con texto gris claro → en oscuro ahora fondo oscuro teñido (rojo/ámbar) con texto claro; (2) variables de tema oscuro subidas en los dos mecanismos (`--text-sm` `#a0b0c0`→`#b8c6d6`, `--text-xs` `#6b8099`→`#8fa4bb`); (3) los colores de zona/categoría, pensados para fondo claro (cabeceras de bloque de Días/Transportes/Alojamiento, chips de leyenda del mapa), se aclaran en oscuro con `color-mix(var(--zc|--mc) 38%, #fff)` — el color de cada zona viaja ahora en la variable CSS `--zc`/`--mc` puesta inline desde `app.js`; (4) aviso `stats-pretrip-note` y `dc-tz` ajustados. Auditoría automática de contraste (JS en el navegador, ratio < 3,5) en Inicio, Días, Hoy, Mapa y Docs: antes ~35 textos por debajo, ahora solo flechas decorativas, emojis y 3-4 etiquetas menores (3,1-3,4). `styles.css?v=83`, `app.js?v=147`.
- **Fichas sin foto en modo oscuro:** el marcador (cuadro gris claro con icono blanco) deslumbraba sobre las tarjetas oscuras. Ahora, en oscuro, fondo `#2c3c56` e icono al 22 % de opacidad (miniaturas de lista, círculos de resumen y tarjeta de «Qué comer»); en claro no cambia. Reglas añadidas al final de `styles.css` en los dos mecanismos de tema (`html[data-theme="dark"]` y `@media (prefers-color-scheme: dark)` con `html:not([data-theme="light"])`).

---

## 2026-10-03 (PC de casa, 2ª parte) — Fotos CONGELADAS: cada ficha lleva una foto fija revisada o ninguna (rama `fotos-congeladas`)

**Problema de fondo:** la app elegía la foto de cada ficha "a posteriori" (`photo:` → `IMAGE_MAP` → archivo local por nombre/alias → resumen de Wikipedia en vivo). Esa adivinanza era la causa de casi todas las fotos que no salían o no correspondían, y cambiaba sola según lo que devolviera Wikipedia.

**Cambios (sin push, en la rama `fotos-congeladas`):**
- **Extraído lo que mostraba cada una de las 212 fichas** (84 de ellas dependían de la adivinanza), todas las imágenes **descargadas, redimensionadas (≤800 px) y guardadas en `img/fotos/`** (163 JPEG, ~14 MB) y **revisadas a ojo en hojas de contacto** (todas, una a una).
- `js/data.js` (DATA_VERSION 64): 178 fichas con `photo: 'img/fotos/<archivo>.jpg'` local fijo; 34 sin foto a propósito (icono neutro de su categoría, regla de Marcos "mejor sin foto que una equivocada"). **Quitadas 11 fotos erróneas o genéricas** que antes se mostraban: El Callejón Colectivo Cũ, Cena ligera antes del bus nocturno, Mercado Ruso (Tuol Tom Poung), Lap Khmer, Bosque de Tra Su, Fruta y café flotante en Cai Rang, Mercado de Tan An, Mercado de Ba Le, Clases de Cocina (las tres mostraban una calle de Hoi An), Trekking al pueblo de Viet Hai, y **Murales de Phùng Hưng** (era una foto aleatoria de `picsum`: rocas en una playa). **Amok del día 11** mostraba un grabado antiguo → ahora la foto real de Fish Amok. 0 referencias a `picsum` en `data.js`.
- `js/app.js` (v141): las fichas (círculos de resumen, miniatura de la lista, tarjeta de "Qué comer", carrusel de la ficha abierta) usan **solo** su `photo` fijo (`data-fixed="1"`); sin foto → icono, y el carrusel se oculta. Ya no se consulta `IMAGE_MAP`, alias ni Wikipedia para fichas. Lo que no son fichas (círculos de zona, iconos de ruta, fondo del tiempo, portada de ciudad) sigue como antes. `precacheCuratedPhotos` ahora solo precarga las fotos locales de las fichas (~163).
- **`CREDITOS_FOTOS.md`** (raíz, el repo es público): archivo → ficha → origen (Wikimedia Commons con enlace a la página del archivo, Pexels, o imagen principal de artículo de Wikipedia).
- **`tools/check_imagenes.py`** (test previo a publicar; `py -3 tools/check_imagenes.py`, código 1 si falla): foto inexistente/corrupta/pequeña/pesada, foto remota o `picsum`, ficha sin foto no declarada en `tools/sin_foto.txt`, **foto compartida entre fichas distintas no autorizada en `tools/fotos_compartidas.txt`** (12 grupos autorizados: el mismo plato o lugar repetido otro día), archivos huérfanos, hashes duplicados, lugares sin lat/lng. Estado: **OK** (212 fichas, 178 con foto, 34 sin). `.gitignore` tiene excepción para ese `.py`.

**Verificado en el navegador local:** recorridas las 25 jornadas (pestañas Lugares y Qué comer): 508 imágenes de ficha, 0 rotas, 0 remotas, 87 correctamente ocultas por no tener foto; el SW precarga las fotos locales (175 entradas en la caché de medios).

**Pendiente (no hecho):** (a) decidir con Marcos si se fusiona `fotos-congeladas` en `main` y se publica (no se ha hecho push); (b) podar `img/places/` (~148 MB, ya casi sin uso en fichas) en un commit aparte tras confirmar qué usan aún portadas/zonas/IMAGE_MAP; (c) paso 4 de la estrategia: página de revisión visual para Marcos (si la pide); (d) 34 fichas sin foto (16 platos hiperlocales + 18 lugares): si Marcos/María tienen fotos propias, basta con meterlas en `img/fotos/`, ponerlas en `photo:` y quitar la ficha de `tools/sin_foto.txt`.

**Archivos:** `js/data.js`, `js/app.js`, `index.html` (`data.js?v=64`, `app.js?v=141`), `img/fotos/*`, `CREDITOS_FOTOS.md`, `tools/*`, `.gitignore`.

---

## 2026-10-03 (PC de casa) — Git reconciliado con `origin/main` + modo offline real (el service worker NUNCA había funcionado en producción)

**1. Git del PC de casa.** Ver `COORDINACION_SESIONES.md` (bloque ✅ 3-oct). Resumen: instantánea local + rama `backup-3oct`, remoto añadido, árbol de trabajo comprobado idéntico a `origin/main` (`599f20a`), `reset --mixed` sin tocar archivos. Los archivos que llegaron por MEGA ya incluían todo el trabajo del PC del trabajo del 2-oct (fix de `makeCircle`, 13+7+8 fotos, platos, tarjetas de aeropuerto, mapa Leaflet) — no hubo que fusionar nada.

**2. Hallazgo: el offline de la app no existía en producción.** `index.html` registraba el service worker con `register('/sw.js')` — ruta absoluta de raíz. En GitHub Pages el sitio vive en `/viajes-marcos-mery/`, así que esa URL es `marcospenas.github.io/sw.js` → **404** (comprobado con `curl`: `/viajes-marcos-mery/sw.js` da 200, `/sw.js` da 404). El SW no se había registrado nunca en los móviles. Además, el `sw.js` antiguo habría fallado igualmente: usaba `cache.addAll()` con una lista de ~200 imágenes (incluidas 4 que se borraron por ser erróneas) y `addAll` rechaza todo si una sola da 404.

**3. Arreglo (modo "sin cobertura" real — idea nº2 de Marcos y tarea "Mapa offline"):**
- `index.html`: `register('sw.js')` (relativo → ámbito `/viajes-marcos-mery/` en producción).
- `sw.js` reescrito (conserva el prefijo `/viajes-marcos-mery/` en el shell): **shell con red primero y caché de respaldo** (las actualizaciones siguen llegando solas con cobertura, sin riesgo de dejar móviles atascados en una versión vieja); precaché tolerante a fallos (uno a uno, un 404 ya no rompe la instalación); **fotos y mosaicos del mapa con caché primero**, guardadas al verlas (límite 900); **resúmenes de la API de Wikipedia** (de donde salen las fotos "en vivo") con caché al instante + refresco en segundo plano; Leaflet (js+css de unpkg) cacheado para que el mapa arranque offline.
- `js/app.js` (`precacheCuratedPhotos`, v→140): con cobertura, una vez al día por versión de datos, y solo cuando el SW ya controla la página, pide al SW que descargue las fotos curadas del itinerario, las imágenes locales de `img/places/` y las miniaturas de Wikipedia de cada ficha.
- **Verificado en local parando el servidor** (simulando sin cobertura): la app arranca, los datos y Leaflet cargan, 56 de 66 fotos de 6 días de muestra cargan (las 10 restantes son las ya catalogadas sin foto real), 128 pines en el mapa. Caché tras la precarga: 76 resúmenes de Wikipedia + 74 imágenes locales + 162 remotas.
- **Límite conocido:** los **mosaicos del mapa solo funcionan offline en las zonas que se hayan visto antes con cobertura** — descargar mosaicos de OSM en bloque va contra su política de uso, así que no se precargan. Los pines, popups, favoritos y "cerca de mí" sí funcionan; el fondo del mapa será gris donde no se haya navegado antes. Para tenerlo offline en el viaje: abrir el mapa con wifi en el hotel y hacer zoom por las ciudades.
- **Primera apertura tras instalar/actualizar:** el SW necesita una visita con cobertura para instalarse y otra para precargar; no es necesario hacer nada especial, solo abrir la app con wifi una o dos veces antes de salir.

**4. 3 sitios sin coordenadas en el mapa** (pendiente de la lista del 30-sep) ya tienen `lat`/`lng` (Photon/OSM): Museo de Minas Terrestres (13.5396, 103.9458), Talleres Artesanales — Reaching Out Arts and Crafts (15.8766, 108.3274), Bến Ninh Kiều (aprox. 10.0342, 105.7875, cerca del embarcadero; sin resultado exacto del geocodificador). Ahora 128/128 pines.

**Archivos:** `sw.js`, `index.html` (registro del SW, `data.js?v=63`, `app.js?v=140`), `js/app.js`, `js/data.js` (DATA_VERSION 62→63). **Sin push todavía** — para que el offline llegue a los móviles hay que publicar (lo decide Marcos).

---

## 2026-10-02 (continuación 7) — Revisión plato por plato de "Qué comer": 13 fotos más, 16 sin encontrar tras búsqueda exhaustiva

Marcos pidió explícitamente revisar uno por uno TODOS los platos nuevos y asegurarse de que cada uno tiene su imagen, con "múltiples comprobaciones" antes de dar algo por imposible. Partiendo de los 27 restaurantes que no resolvían ninguna imagen (ver continuación 5), se intentó cada uno con 2-4 variantes de términos de búsqueda en Wikimedia Commons:

**13 fotos nuevas encontradas y verificadas a ojo:**
- Bánh Mì, Bánh Mì de viaje en bus (mismo bocadillo, foto real genuina del plato — antes dependían de resolución implícita por alias, ahora verificadas y con `photo:` directo)
- Lok Lak, Loc Lac de despedida de Siem Reap (mismo plato, reutilizada la misma foto real)
- Cerveza Angkor junto al Tonlé Sap (botellas de Angkor Beer reales)
- Café de despedida en el Old Quarter (cà phê sữa đá preparándose con el filtro phin)
- Samlor Kor Ko, Bobor (congee de pollo, foto tomada en Psar Chaa Market — la misma ciudad, Siem Reap)
- Coco fresco en la playa (coco entero con pajita, foto real — la primera encontrada mostraba la pulpa raspada, no el coco bebido, se descartó y se buscó otra)
- Nem Nướng Cái Răng, Bánh Tráng Cuốn Thịt Heo, Miến Lươn (fotos específicas del plato exacto)
- Banquete de marisco a bordo (reutilizada la foto de marisco ya verificada para otras entradas genéricas de "marisco de la zona")

**Un caso rechazado explícitamente:** para "Bánh Đập" se encontró un archivo en Commons titulado igual, pero resultó ser una **ilustración dibujada a mano, no una fotografía real** — descartada por no cumplir el criterio de "foto real verificada", queda sin imagen en vez de usar un dibujo.

**16 platos sin ninguna foto real encontrada en Commons, tras búsqueda exhaustiva con variantes (confirmado, no por falta de intentos):** Khmer Red Curry (Kari Sach Moan), Lẩu Mắm, Khô Cá Lóc, Cơm Gà Hội An, Hoành Thánh Chiên, Bánh Đập (ver nota de la ilustración), Bún Mắm Nêm, Chè Huế, Bánh Ép, Vả Trộn, Nem Chua Yên Mạc, Rượu Kim Sơn, Cá Rô Tổng Trường, Tu Hài Nướng, Bề Bề Rang Muối, Comida casera en Viet Hai. Son en su mayoría platos muy regionales/hiperlocales (especialidades de un solo pueblo o puesto) sin presencia en bancos de imágenes libres — ni Commons ni Pexels tienen cobertura. Quedan con el icono de categoría neutro en vez de sin foto en blanco (ver continuación 6).

**Archivos:** `js/data.js` (DATA_VERSION 61→62, 13 fotos directas nuevas), `index.html`, `01_ESPECIFICACIONES/AUDITORIA_IMAGENES_CLASIFICADA.json` (192 fichas en total ahora, incluyendo platos añadidos después de la auditoría original de 167).

---

## 2026-10-02 (continuación 6) — 2 bugs más del mismo patrón: botón "Ver restaurantes" y miniaturas de "Lugares"

Mismo barrido: Marcos reportó que el botón "Ver restaurantes →" no llevaba a ningún sitio. Causa: llamaba a `showDayTab('lugares')` en vez de `showDayTab('comer')` (copy-paste del botón de arriba, "Ver todos los lugares"). Corregido. De paso, los círculos individuales (`makeCircle`) tenían el mismo problema — tanto los de "Qué ver" como los de "Qué comer" navegaban siempre a "Lugares" al hacer clic, nunca a "Qué comer" — se añadió un parámetro `targetTab` para que cada círculo sepa a qué pestaña pertenece.

**Segundo hallazgo, incienso del mismo bug raíz:** la vista "Lugares" (acordeón) tenía el mismo problema que ya se arregló en los círculos — el `<img>` de la miniatura no llevaba `src=""` explícito, así que cuando no había foto el navegador mostraba el icono nativo de "imagen rota" en vez de ocultarse (la regla CSS `[src=""] { display:none }` nunca llegaba a aplicar). Se corrigió añadiendo `src=""` y, a petición de Marcos ("pondría una imagen neutra... que no llame la atención"), se sustituyó el emoji de colores por el mismo icono `CIRCLE_ICONS` gris apagado ya usado en los círculos — consistente en toda la app.

**Archivos:** `js/app.js` (botón "Ver restaurantes" corregido, `makeCircle`/`lugarCardHtml` con tab/icono correctos, v→137), `css/styles.css` (`.lugar-thumb-fallback-icon` gris neutro, v→76).

---

## 2026-10-02 (continuación 5) — Bug sistémico encontrado: `data-photo` nunca se pasaba a los círculos de vista previa

Marcos pidió revisar sistemáticamente que todo el contenido nuevo tuviera foto, señalando (con razón) que tener que repetirlo caso por caso no debería hacer falta para algo tan básico. Al hacer un barrido real en el navegador (simulando la resolución de imagen de las 212 fichas del itinerario, no solo mirando el código) se encontró la causa raíz real:

**El bug:** `makeCircle()` en `app.js` — la función que pinta los círculos de "Qué ver"/"Qué comer" en el resumen del día — nunca incluía el atributo `data-photo` en el `<img>`, a diferencia de `lugarCardHtml()` (la vista de "Lugares" completa), que sí lo hacía. Resultado: **cualquier ficha que dependiera de su `photo:` directo (la fuente "verificada", máxima prioridad) para mostrar imagen se veía en blanco en el resumen del día**, aunque esa misma foto sí se viera perfectamente al entrar en la pestaña "Lugares". Esto explica la gran mayoría de círculos en blanco que Marcos llevaba reportando — no eran huecos de contenido, era un bug de renderizado que ocultaba fotos que sí existían.

**Segundo hallazgo, relacionado:** cuando de verdad no hay ninguna foto disponible (ni directa, ni por alias, ni local), el `<img>` se quedaba con `src=""` para siempre — un círculo liso del color de fondo, indistinguible de "roto" o "cargando". Se añadió un fallback real: cada círculo ahora muestra de fondo el icono de categoría (ya existía un objeto `CIRCLE_ICONS` con iconos SVG currados por tipo — monumento, templo, mercado, playa, naturaleza, restaurante, café — pero nunca se había conectado a ningún sitio del código). A petición de Marcos, el fallback se dejó con fondo gris neutro y el icono apagado (`opacity:.45; filter:grayscale(1)`), para que no llame la atención ni parezca un elemento de diseño — pasa desapercibido.

**Barrido completo de las 212 fichas (resolviendo en el navegador real, no por inspección de código):** 78 ya tenían foto directa — las 78 cargan bien, 0 rotas. De las 134 que dependían de alias/caché local/Wikipedia en vivo, 42 no resolvían nada. Se buscaron en Commons y se añadieron fotos reales verificadas a ojo para: Bánh Cuốn, Trey Aing, Nom Ansom Chek, Cá Lóc Nướng Trui (reuso), Nem Lụi Huế, Chè Bắp, Mắm Châu Đốc — quedan 35 sin foto real disponible tras varias búsquedas, la mayoría platos muy regionales sin cobertura en Commons o momentos de experiencia sin un plato/lugar concreto que fotografiar (p.ej. "Banquete de marisco a bordo", "Coco fresco en la playa") — correctamente sin foto, ahora con el icono neutro en vez de blanco.

**Archivos:** `js/app.js` (`makeCircle()` ahora pasa `data-photo` y pinta el fallback de `CIRCLE_ICONS`, v→136), `css/styles.css` (`.photo-circle-fallback` con fondo gris neutro, v→75), `js/data.js` (7 fotos directas nuevas, DATA_VERSION→61), `index.html`.

---

## 2026-10-02 (continuación 3) — 7 platos de la ampliación de "Qué comer" se quedaron sin foto: corregido

Marcos mandó capturas navegando la app en vivo mostrando varios círculos en blanco en "Qué comer". Causa: los platos añadidos en la tanda de ampliación "Qué comer" (sincronizada por MEGA, ver commit `c028ae8`) se escribieron solo con `notes`, sin `photo` ni alias en `WIKI_ARTICLES` — nunca pasaron por el pipeline de resolución de imágenes. Afectaba a: **Nem Rán (Chả Giò), Bún Đậu Mắm Tôm, Xôi Xéo, Nom Kroeung, Num Pang, Prahok Ktis, Nom Banh Chok Samlor Khmer**. Buscadas en Wikimedia Commons, descargadas y verificadas a ojo antes de aplicar (misma rigurosidad que el resto de la auditoría) — las 7 fotos son específicas del plato exacto, ninguna genérica.

**Nota para la próxima vez que se añada contenido nuevo en bloque:** después de escribir fichas nuevas (sitios o platos), comprobar que cada una resuelve una foto real antes de darlo por terminado — no basta con el texto. `AUDITORIA_IMAGENES_CLASIFICADA.json` solo cubría las 167 fichas que existían el 1-oct; estas 7 son nuevas y se han añadido al JSON (ahora 174 fichas en total).

**Archivos:** `js/data.js` (DATA_VERSION 57→58, 7 fotos directas nuevas), `index.html` (`data.js?v=58`), `01_ESPECIFICACIONES/AUDITORIA_IMAGENES_CLASIFICADA.json` (7 fichas nuevas añadidas).

---

## 2026-10-02 (continuación 2) — Bancos de fotos libres (Pexels) para platos genéricos sin cobertura en Commons

Marcos pidió explícitamente buscar solución para los sitios sin foto en Commons, aclarando que no le preocupa usar una foto "de Google" porque la app es de uso privado. **Aclarado antes de aplicar nada:** el repo de esta app es en realidad **público** en GitHub (`github.com/MarcosPenas/viajes-marcos-mery`, ver `CLAUDE.md`), así que una foto de Google Imágenes (normalmente de un tercero sin licencia clara de reuso) sí podría dar problemas de derechos si el repo gana visibilidad. En su lugar se usó **Pexels** (banco de fotos con licencia libre de uso y modificación, sin necesidad de atribución) para los casos donde el hueco es un **concepto genérico** (un plato, un paisaje) y no un lugar/marca concreto:

- **Ốc (caracoles de río)** (25-nov): foto real de caracoles salteados con maíz y ajo frito.
- **Dê nướng (cabra a la parrilla)** (24-nov) y **Dê (cabra) en distintas preparaciones** (25-nov): misma foto de brochetas de cabra a la brasa (mismo concepto genérico, aceptable compartir).
- **Marisco de Da Nang** (21-nov), **Marisco de Cat Ba** (26-nov) y **Último marisco en Cat Ba** (28-nov): misma foto de marisco a la plancha recién servido (3 entradas genéricas de "marisco de la zona", sin plato específico identificable — compartir es aceptable, mismo criterio que Mì Quảng en 2 días).
- **Pueblos rurales, arrozales y palmeras de azúcar** (12-nov, Siem Reap): foto aérea real de arrozales, palmeras y aldeas camboyanas.

**Criterio para NO usar foto de stock en el resto de huecos (deliberado, no por falta de tiempo):** los ~24 casos restantes (Mercado Ruso, Phare Circus, Victoria Nui Sam Lodge, Ba Trai Dao, Viet Hai village, Talleres Artesanales, Murales de Phùng Hưng, etc.) son **lugares o espectáculos concretos y reconocibles**, no conceptos genéricos — una foto de stock de "un circo cualquiera" o "un mercado cualquiera" los representaría tan mal como el alias equivocado que motivó toda esta auditoría en primer lugar (ej. probado "circus acrobat performance" en Pexels para Phare: salió una acróbata occidental con malla de lentejuelas, nada que ver con el espectáculo real de narrativa jemer contemporánea de Phare — descartado). Para esos, sin foto sigue siendo mejor que una que induzca a error.

Verificado en el navegador (localStorage limpiado, recarga, día 25-nov/Tam Coc-Ninh Binh, pestaña "Qué comer") que las fotos cargan a tamaño completo.

**Archivos:** `js/data.js` (DATA_VERSION 56→57, 4 fotos directas nuevas cubriendo 7 fichas), `index.html` (`data.js?v=57`).

---

## 2026-10-02 (continuación) — 8 fotos reales más para los `GENERIC_IMAGE`/`DUPLICATE` restantes

Continuando el plan de corrección de imágenes (empezar por los grupos de menor número de imágenes distintas): tras comprobar que `AUDITORIA_IMAGENES_CLASIFICADA.json` estaba desactualizado (no se regeneró tras la última tanda sincronizada por MEGA — varios `GENERIC_IMAGE`/`DUPLICATE` del JSON ya tenían foto real en `data.js`), se recalculó el estado real contra `data.js` v55: de los 47 casos del JSON, **40 seguían realmente sin foto propia** (7 ya se habían arreglado sin que el JSON se actualizara). De esos 40, se buscaron en Wikimedia Commons, descargaron y verificaron a ojo antes de aplicar:

- **Chợ nổi Cái Răng (Mercado Flotante de Cai Rang)** (17-nov): antes picsum genérico → foto real de una barca vendiendo fruta a turistas en el mercado flotante.
- **Chợ đêm Hội An (Mercado Nocturno de los Farolillos)** (18-nov): sin foto → foto real nocturna de barcas cargadas de farolillos de colores en el río Thu Bon.
- **Old Quarter Hoi An (paseo introductorio)** (18-nov): sin foto → reutilizada la misma foto real del casco antiguo que ya tiene "Old Quarter (bono, 5 monumentos)" (19-nov) — es literalmente el mismo sitio real, duplicado aceptable por convención del proyecto.
- **Bánh Mì Phượng** (20-nov): compartía alias genérico `Bánh_mì` con la ficha genérica del bocadillo → foto real del interior/cartel de la tienda específica.
- **Montaña Sam (Nui Sam)** (17-nov): alias genérico `An_Giang` → foto real de la montaña vista desde la calle de Chau Doc.
- **Calle del incienso de Thuy Xuan** (22-nov, Hue): compartía alias `Perfume_River` indebidamente → foto real de los manojos de varillas de incienso de colores secándose (la estampa icónica de Thuy Xuan), categorizada en Commons como "2007 in Huế".
- **Ngu Lam Peak** (28-nov, Cat Ba): picsum genérico → foto real de las vistas kársticas desde el mirador.
- **Bun Ca** (16-nov, restaurante): alias genérico `Vietnamese_cuisine` → reutilizada la foto real ya verificada de "Bún Cá Châu Đốc" (mismo plato, misma región, un día después) — duplicado aceptable, mismo criterio que Mì Quảng en 2 días.

**No se encontró foto real específica en Commons** (búsqueda nueva, confirmando/ampliando hallazgos de sesiones anteriores): Ốc (caracoles de río), Victoria Nui Sam Lodge, Phare Circus, Lotus Silk Farm, Mercado Ruso, Talleres Artesanales, Mercado nocturno Son Tra, Aldea de Frescos de Da Nang, Viet Hai village, Ba Trai Dao, Marisco (Da Nang/Cat Ba), Dê (cabra). Quedan sin foto a propósito — mejor eso que una equivocada o forzada a compartir sin sentido.

Verificado en el navegador (localStorage limpiado, recarga, día 18-nov/Can Tho→Hoi An abierto) que las 4 fotos de ese día cargan correctamente.

**Archivos:** `js/data.js` (DATA_VERSION 55→56, 8 fotos directas nuevas), `index.html` (`data.js?v=56`).

**Pendiente:** regenerar `AUDITORIA_IMAGENES_CLASIFICADA.json` con el estado real tras esta tanda (y la anterior sincronizada por MEGA) — se quedó desactualizado dos veces seguidas por no regenerarse inmediatamente después de cada tanda de correcciones, como indica el propio plan en `CONTINUIDAD.md`. Quedan ~24 casos reales sin foto (los listados arriba como "no encontrada" + los que compartían exclusivamente entre sí, p.ej. Dê/Marisco).

---

## 2026-10-02 — Contenido rico (description/tips) para 4 huecos reales de Hue y Cat Ba

Dentro de la tarea ALTA prioridad "Contenido rico de Hue, Tam Coc/Ninh Binh y Cat Ba" (pendiente desde el 28-sep): al revisar `data.js` con un script, resultó que la mayoría de ese bloque YA tenía contenido (añadido en sesiones del 29-sep al 1-oct) — solo quedaban 4 sitios reales sin `description`/`tips` en todo el rango 21-29 nov, más una ficha "Sitios pendientes del Old Quarter" que es intencionalmente un cajón de sastre genérico (no un sitio concreto, se deja tal cual). Investigado con WebSearch y escrito contenido real para:

- **Mercado nocturno de Dong Ba** (día 22-nov, Hue): horario real (5:00-19:00, no es un mercado nocturno propiamente dicho pese al nombre — eso se explica en la descripción), qué hay en cada planta, mejores horas para comprar/fotografiar, consejo de regateo.
- **Paseo junto al río Perfume** (día 22-nov, Hue): qué son los paseos en barco-dragón con música ca Huế (Patrimonio Inmaterial UNESCO), precios reales (100.000-250.000 VND el cruce de 1h, desde 300.000 VND/h alquiler de barco entero), alternativa gratis del paseo peatonal.
- **Atardecer en Flamingo Cat Ba Resort** (día 26-nov, Cat Ba): qué es el resort (arquitectura "bosque vertical", 3 torres), la piscina infinita como mirador de atardecer accesible sin ser cliente, cercanía a las playas Cat Co 1/2.
- **Ba Trai Dao (Isla de los 3 melocotones)** (día 27-nov, Cat Ba): aviso importante no documentado antes — la playa solo es visible 2-4h al día en marea baja, el resto del tiempo la marea la cubre por completo.

Verificado en el navegador (localStorage limpiado, recarga, tarjeta de Mercado de Dong Ba abierta) que el contenido nuevo se renderiza correctamente.

**Archivos:** `js/data.js` (DATA_VERSION 54→55), `index.html` (`data.js?v=55`).

---

## 2026-10-01 (continuación 3) — Método de "hojas de contacto" para revisar las 102 `CHECK_MANUALLY`: 15 fichas procesadas, 12 fotos erróneas encontradas y corregidas

**Problema de escala:** revisar 102 imágenes una por una (navegar + mirar + decidir) habría costado demasiado. **Solución:** un script descarga las 102 imágenes actuales (las que ya carga la app hoy) y las monta en "hojas de contacto" — collages de 12 fotos en miniatura con su nombre y fecha debajo — para poder comparar muchas imágenes de un vistazo real, no solo por nombre de archivo. 9 hojas cubrieron las 102 fichas.

**Resultado de la primera pasada visual (9 hojas, 102 fichas):**
- **~84 correctas a simple vista** (coinciden claramente con lo que describen)
- **12 confirmadas incorrectas** tras ver la miniatura con claridad
- **3 marcadas "sospechosas" en la hoja de contacto, verificadas a resolución completa y resultaron SÍ ser correctas** (Museo del Genocidio Tuol Sleng mostraba el monumento del propio recinto, no la prisión — correcto; Ho Thuy Tien mostraba el cartel de entrada real; Ciudadela de Hoa Lu mostraba un jardín de un templo del propio recinto)

**Las 12 fotos confirmadas incorrectas y su corrección:**

| Sitio | Mostraba (incorrecto) | Corregido a |
|---|---|---|
| Lago B-52 (Hữu Tiệp Lake) | Un monumento genérico | Foto real de los restos del B-52 hundidos en el lago |
| Palacio Real de Phnom Penh | Un skyline urbano genérico | La Pagoda de Plata real, dentro del recinto del Palacio |
| Marble Mountains | Una montaña volcánica negra (¡nada que ver!) | Las montañas de mármol reales vistas desde la ciudad |
| Puente del Dragón (Da Nang) | Un parque genérico | La cabeza del dragón dorado real |
| Puente Thanh Toan (Hue) | Una vista aérea de ciudad genérica | El puente cubierto real sobre el estanque de lotos |
| Pagoda Bich Dong | Una foto histórica de personas (¡nada que ver!) | La pagoda real encajada en el acantilado |
| Cueva Trung Trang (Cat Ba) | Una vista aérea de campos de cultivo | El interior real de la cueva con estalactitas |
| Aldea de cerámica de Thanh Ha | Las ruinas de My Son (alias mal puesto desde el 29-sep) | Un alfarero real trabajando en el torno |
| Murales de Phùng Hưng | Una mujer con un barril de cerveza (¡nada que ver!) | Sin foto — no hay ninguna real en Commons |
| Mercado Ruso (Tuol Tom Poung) | Un skyline urbano genérico | Sin foto — no hay ninguna real en Commons |
| Talleres Artesanales (Hoi An) | El Puente Japonés otra vez (archivo local mal etiquetado) | Sin foto — borrado el archivo local erróneo |
| Phare, The Cambodian Circus | Gente charlando en un parque sin relación | Sin foto — no hay ninguna foto real de una actuación en Commons |
| West Baray (Plan A) | Una imagen satelital/mapa, no una foto real | Sin foto — no hay ninguna foto real del embalse en Commons |

**Todas las fotos nuevas descargadas y miradas a resolución completa antes de aplicar** — mismo método de siempre, nunca por nombre de archivo o coincidencia de alias.

**Las 9 hojas de contacto cubrían las 102 `CHECK_MANUALLY` completas** (no solo la primera) — se miraron las 9 de un tirón. Los 87 casos restantes que no mostraban ningún problema visible en la miniatura se reclasificaron a un estado nuevo, **`OK_VERIFIED_THUMB`**, distinto de `OK_VERIFIED`: significa "visto de verdad, coincide con lo que describe", pero en miniatura 260×260 dentro de una hoja de contacto, no a resolución completa de forma individual como los `OK_VERIFIED` originales. Es un nivel de confianza intermedio — mucho más fiable que "el nombre del alias suena bien" (el problema original que motivó toda la auditoría), pero no tan exhaustivo como mirar cada imagen a tamaño completo una por una.

**Estado final de la auditoría de las 167 fichas:** `OK_VERIFIED` 33 (resolución completa) + `OK_VERIFIED_THUMB` 87 (miniatura, hoja de contacto) + `GENERIC_IMAGE` 20 + `DUPLICATE` 17 + `PENDING_IMAGE` 10 = 167. **Las 102 `CHECK_MANUALLY` originales ya no existen como categoría — todas revisadas.** Si Marcos navegando la app ve algo que no encaje en un `OK_VERIFIED_THUMB`, decir el sitio concreto para mirarlo a resolución completa (el método de las últimas semanas: reportar en vivo + corregir al momento sigue funcionando bien).

**Archivos:** `js/data.js` (DATA_VERSION 51→52, 8 fotos directas nuevas/corregidas), `js/app.js` (6 alias eliminados — ya no apuntan a artículos equivocados —, v→133), `index.html`, `01_ESPECIFICACIONES/AUDITORIA_IMAGENES_CLASIFICADA.json` (actualizado: 15 fichas reclasificadas), `img/places/talleres_artesanales_hoi_an.jpg` (borrado, contenido erróneo).

---

## 2026-10-01 (continuación 2) — Primera tanda de correcciones de la auditoría: 9 casos de los 46 `GENERIC_IMAGE`/`DUPLICATE`

Siguiendo el plan documentado en `CONTINUIDAD.md` (empezar por `GENERIC_IMAGE`+`DUPLICATE`, mayor impacto con menos imágenes distintas que buscar), se procesaron los grupos más claros:

**4 fotos reales encontradas, verificadas a ojo y aplicadas (pasan a `OK_VERIFIED`):**
- Mercado de pescado de Thanh Ha → foto real de mercado matutino de Hoi An (antes: foto genérica de calle sin relación con un mercado)
- Atardecer en Flamingo Cat Ba Resort → foto real de la piscina infinita del resort con vistas a la bahía (antes: compartía la foto genérica de Lan Ha Bay con otros 3 sitios)
- **Old Quarter (bono, 5 monumentos), día 19-nov en Hoi An** → foto real del casco antiguo de Hoi An. **Este no era solo un duplicado, era contenido erróneo**: el alias apuntaba a `Old_Quarter,_Hanoi` (¡Hanói, no Hoi An!), heredado de cuando ambas ciudades usan la expresión "Old Quarter" para cosas distintas
- Bún Cá Châu Đốc → foto real de un puesto callejero preparando sopa de fideos con pescado (antes: foto genérica "Vietnamese_cuisine")

**5 casos que la reconciliación del 30-sep (PC del trabajo) había vuelto a introducir sin saberlo** — ya se habían corregido el 29-sep por la noche (quitarles el alias genérico, dejarlas sin foto en vez de una compartida/equivocada), pero al sincronizar por MEGA los archivos del PC de casa sobrescribieron esa corrección sin que el PC del trabajo lo supiera (`.git` no viaja por MEGA, ver Parte 19). Vueltos a quitar hoy:
- Café Phố Cổ (duplicaba con Lago Hoan Kiem)
- Victoria Nui Sam Lodge (duplicaba con Montaña Sam)
- Mercado nocturno Son Tra y Aldea de Frescos de Da Nang (ambas con la foto genérica de Da Nang/Puente del Dragón)
- Lotus Silk Farm (duplicaba con "Pueblos rurales...")

**Archivos:** `js/data.js` (DATA_VERSION 50→51, 4 fotos directas nuevas), `js/app.js` (5 alias genéricos quitados, v→132), `index.html`, `01_ESPECIFICACIONES/AUDITORIA_IMAGENES_CLASIFICADA.json` (actualizado a mano: 23 `OK_VERIFIED`, 20 `GENERIC_IMAGE`, 17 `DUPLICATE`, 102 `CHECK_MANUALLY`, 5 `PENDING_IMAGE` nuevos — los 5 que se quedaron sin foto a propósito).

**Pendiente de esta misma tanda (quedan ~11 grupos `GENERIC_IMAGE`/`DUPLICATE` sin procesar, sin fotos reales encontradas en Commons tras buscar):** Calle Trần Phú y Mercado de Tan An/Ba Le (Hoi An, siguen con la foto genérica de la ciudad), Clases de Cocina, Ốc/Dê cabra (platos sin foto específica en Commons), Lap Khmer. Los que SÍ se consideran aceptables por ser el mismo sitio/plato real (no se tocan): Chợ Châu Đốc en dos días distintos, Cai Rang mercado+fruta flotante, Mì Quảng en Hoi An y Da Nang (mismo plato, dos días), Old Quarter Hanói en 2 fichas de Hanói.

**Después de esto, sigue pendiente lo más grande:** las 102 fichas `CHECK_MANUALLY` — ninguna comprobada visualmente todavía, es la mayoría del itinerario.

---

## 2026-10-01 (continuación) — 2 fotos duplicadas más corregidas (quedaron a medias el 29-sep)

Al retomar la sesión, dos fixes de fotos quedaron a medio hacer el 29-sep cuando la sesión se cortó a mitad de búsqueda (ver nota de continuidad):
- **"Pescado de agua dulce del Mekong"** (restaurante, día 16-nov): el alias genérico `Mekong_Delta` resolvía a una foto de un puente, no de comida. Sustituido por una foto directa verificada de Cá Lóc Nướng Trui (pescado de río a la brasa, plato típico del Delta).
- **"Ninh Kieu Footbridge"** (día 17-nov): compartía foto exacta con "Bến Ninh Kiều (Muelle de Ninh Kieu)" — mismo caso que el user reportó con captura el 29-sep. Sustituida por una foto directa verificada del puente peatonal real (con su pabellón en forma de loto).

Ambas verificadas a ojo (descargadas y miradas) antes de aplicar, mismo método de siempre.

**Archivos:** `js/data.js` (DATA_VERSION 49→50), `index.html` (`data.js?v=50`).

---

## 2026-10-01 — Auditoría formal de imágenes: 167/167 catalogadas y clasificadas en 6 estados

Marcos pidió explícitamente (tras varios intentos previos que no llegaron a este nivel de rigor) una auditoría formal de TODAS las imágenes del itinerario, en dos fases, **sin modificar ninguna imagen todavía**:

**Fase 1 — Extracción completa.** Por cada lugar/restaurante del itinerario: ID (`fecha|nombre`), nombre, ciudad, imagen actual, URL original, origen (de qué mecanismo de `loadWikiPhoto()` viene: `photo:` directo / `IMAGE_MAP` / caché local / Wikipedia en vivo), y con qué otros sitios comparte la misma imagen exacta. Recogido **desde el propio navegador en vivo** (no una reimplementación en Node aparte — la lección de hoy mismo con el bug de `IMAGE_MAP` ya enseñó que reimplementar la lógica fuera del navegador real tiene puntos ciegos). Resultado: **167 de 167** (128 lugares + 39 restaurantes, coincide exactamente con el total real de `data.js` — condición que Marcos marcó como obligatoria antes de dar la tarea por terminada). Guardado en `01_ESPECIFICACIONES/AUDITORIA_IMAGENES.json`.

**Fase 2 — Clasificación en 6 estados**, usando exclusivamente los datos ya recogidos en la fase 1 (sin volver a comprobar nada nuevo):

| Estado | Nº | Criterio aplicado |
|---|---|---|
| `OK_VERIFIED` | 19 | Comprobado **visualmente, píxel a píxel**, en esta misma sesión (no solo por coincidencia de nombre) |
| `DUPLICATE` | 19 | Comparte imagen exacta con otro sitio y no encaja en `GENERIC_IMAGE` |
| `GENERIC_IMAGE` | 27 | La imagen viene de un alias genérico de ciudad/región/categoría de plato (`Hội_An`, `Da_Nang`, `An_Giang`, `Lan_Ha_Bay`, `Siem_Reap_province`, `Vietnamese_cuisine`, `Seafood`, `Goat_meat`, `Cambodian_cuisine`, `Hanoi`, `Perfume_River` en un caso, `Bánh_mì` en un caso), no de una fuente específica del lugar/plato concreto |
| `CHECK_MANUALLY` | 102 | Resuelta por coincidencia de nombre/alias (Wikipedia o archivo local cacheado) pero **nunca comprobada visualmente** — es la mayoría honesta: la app funciona y casi todo "carga algo", pero no está verificado que esa foto sea realmente la correcta |
| `WRONG_IMAGE` | 0 | Ninguna confirmada como incorrecta en esta pasada (requeriría comprobación visual fresca de las 102 `CHECK_MANUALLY`, que es el siguiente paso) |
| `PENDING_IMAGE` | 0 | Ninguna sin resolver — las 167 cargan *algo* |

**Hallazgo honesto más importante de esta auditoría:** de 167 sitios, solo 19 (11%) tienen la imagen verificada de verdad a ojo. El resto funciona porque el nombre/alias "suena a" lo correcto, que es exactamente el tipo de falso positivo que las auditorías anteriores (por script, por nombre de archivo) no podían pillar — y es la razón de que Marcos haya tenido que pedir esto varias veces.

**Bug propio corregido durante la clasificación:** el primer script marcaba "Bánh Mì" (genérico, día 9) como `GENERIC_IMAGE` solo por compartir alias con "Bánh Mì Phượng" (que sí lo es, es una tienda específica) — corregido antes de guardar el resultado final.

**Archivos nuevos (no se tocó ninguna imagen ni el algoritmo de resolución):** `01_ESPECIFICACIONES/AUDITORIA_IMAGENES.json` (extracción completa), `01_ESPECIFICACIONES/AUDITORIA_IMAGENES_CLASIFICADA.json` (con estado + motivo por entrada). **Siguiente paso, pendiente de que Marcos lo pida:** revisar visualmente las 102 `CHECK_MANUALLY` una por una y decidir sobre las 27 `GENERIC_IMAGE` / 19 `DUPLICATE`.

---

## 2026-09-30 (continuación 3) — "Cerca de mí" pasa de foto fija a seguimiento en vivo

Marcos preguntó, tras ver el mapa nuevo: "¿si me voy moviendo me detecta ese mapa?" — la respuesta honesta era que no, `showNearMe()` solo hacía una lectura puntual (`getCurrentPosition`) al pulsar el botón, no seguía la posición.

**Cambio:** `showNearMe()` ahora usa `navigator.geolocation.watchPosition()` en vez de una lectura única. Mientras está activo:
- Un punto azul con pulso (`_youAreHereMarker`, `L.circleMarker`) se mueve en el mapa a cada actualización de posición del navegador, con la precisión (±metros) en el popup
- La primera vez que llega la posición, el mapa centra y hace zoom ahí automáticamente
- La lista de "sitios cercanos" del panel se recalcula en cada actualización, no solo al abrir
- El botón cambia a "🔴 Siguiendo en vivo — toca para parar"; tocarlo de nuevo llama a `stopNearMeTracking()`, que limpia el `watchPosition`, quita el punto azul y oculta el panel
- Si el usuario sale de la pestaña "Mapa" (a Días, Hoy, etc.) el seguimiento se para solo (`stopNearMeTracking()` añadido al limpiador de vista en `renderView`) — para no gastar batería de fondo sin que se note

**Verificado sin GPS real** (el navegador de esta sesión no tiene ubicación física): se sustituyó `navigator.geolocation.watchPosition` por una función que simula 3 posiciones caminando cerca del Lago Hoan Kiem cada 800ms, confirmando que el punto azul se mueve, el panel de cercanía se recalcula, y que tocar el botón de nuevo para el seguimiento y limpia todo correctamente.

**Archivos:** `js/app.js` (`showNearMe`, `stopNearMeTracking`, `updateNearMePanel`, `_geoWatchId`/`_youAreHereMarker` — v→131), `css/styles.css` (botón activo en rojo, animación de pulso del punto — v→73), `index.html`.

---

## 2026-09-30 (continuación 2) — Mapa propio con Leaflet: se abandona el iframe de My Maps

Marcos, después de varias idas y vueltas con el My Maps embebido ("no se corresponde con mis mapas", "ese mapa está incompleto"), aclaró el problema de raíz: **el documento "Vietnam" de My Maps no era ni siquiera su mapa real** — lo creó una sesión anterior como contenedor para importar los CSV de sus listas de Google Maps — y además, comprobado directamente en My Maps (tabla de datos de la capa "Hue": 18 filas reales), la mayoría de los puntos nunca llegaron a geolocalizarse durante esa importación: solo se plantaba un pin por capa (la ciudad), el resto se quedaba como texto sin coordenadas. Marcos propuso la solución correcta: mapa propio con Leaflet, sacando los puntos progresivamente, con categoría/descripción/día/favorito/visitado y "cerca de mí".

**Lo que se ha construido:**
- **125 de 128 sitios del itinerario geolocalizados** con coordenadas reales (`lat`/`lng` añadidos directamente a cada `place` de `js/data.js`). Fuente: Wikimedia/OSM vía el geocodificador **Photon** (komoot.io) — Nominatim (el habitual) devolvió **429 Too Many Requests** por el tráfico compartido del sandbox, no por nada nuestro; Photon no tiene ese límite tan estricto.
- **Verificación de calidad de cada coordenada**, no solo "¿hay resultado?": cada punto se comprobó contra el centro real de su ciudad (o de las dos ciudades, en días de trayecto) — cualquier resultado a más de 60 km se descartaba como coincidencia de nombre equivocada (ej. "Old Quarter Hoi An" resolviendo a un hotel en Hanói, "Wat Phnom" resolviendo a un pueblo a 260 km) y se sustituía por el centro de la ciudad correcta. 17 casos corregidos así; 3 sitios sin ningún resultado se quedan sin coordenadas por ahora.
- **`renderMap()` reescrito por completo**: ya no hay iframe de My Maps en ningún sitio de la app. Mapa Leaflet propio con:
  - Pines coloreados por categoría (`PLACE_TYPE_META`: templo, monumento, museo, mercado, naturaleza, playa, café, actividad), con leyenda arriba
  - Popup por sitio: día + ciudad, nombre, notas, y botones ★ (favorito) / ✓ (visitado) / "Ver día →"
  - **Favorito y visitado persistentes** (`DB.placeState`, guardado en localStorage vía el mismo `save()` de siempre)
  - **Botón "Cerca de mí"**: geolocalización del navegador + distancia real (fórmula de Haversine) a los sitios más cercanos, ordenados
- **Mini-mapa del día** (pestaña "Mapa" dentro de cada día) también reescrito: antes usaba `trip.mapPoints`, que **ni siquiera existía en `data.js`** (bug real preexistente, la función habría fallado en cuanto se llamara) — ahora usa los mismos puntos reales del día, coloreados igual que el mapa general.

**Bug encontrado y corregido de paso:** los mosaicos del mapa (CartoDB, `basemaps.cartocdn.com`) ya no cargan sin API key — esto **no lo rompí yo hoy**, el código viejo usaba la misma URL y habría fallado igual. Cambiado a los mosaicos estándar de OpenStreetMap (gratis, sin clave, confirmado con petición real). Para el modo oscuro, en vez de un segundo set de mosaicos (que también pediría clave), se invierte el mapa con CSS (`filter: invert(1) hue-rotate(180deg)`), truco estándar para mapas OSM en modo oscuro.

**Bug propio encontrado durante la construcción:** al reemplazar el `renderMap()` viejo, quedó una copia duplicada de `switchMapTab`/`promptMyMapsUrl`/`initLeaflet` más abajo en el archivo que pisaba silenciosamente las funciones nuevas (en JS, la última declaración de una función gana). Detectado revisando el archivo tras el primer intento, eliminado.

**Bug del script de fusión de coordenadas (detectado y corregido antes de aplicar nada):** el primer intento de insertar `lat`/`lng` en `data.js` con una expresión regular capturaba hasta el final de línea con `[^\n]*`, que en las fichas de una sola línea (`{ name: 'X', type: 'Y', notes: 'Z' }`) incluía el `}` de cierre — el resultado era sintaxis inválida. Revertido con `git checkout` y rehecho insertando justo después de `type: '...',`, verificado con `node -e "new Function(...)"` antes de dar nada por bueno.

**Interrupción durante la sesión:** un fallo temporal del verificador de permisos de la plataforma (no relacionado con esto, ni con la conexión de Marcos) bloqueó todas las herramientas (comandos, navegador) durante varios minutos justo cuando tocaba verificar el mapa en directo — de ahí que Marcos viera la zona del mapa vacía en un momento dado. Resuelto solo; verificado en cuanto se recuperó el acceso.

**Verificado en el navegador:** mapa cargando con mosaicos reales, marcadores agrupados correctamente por región (Hanói, Hue/Da Nang, Ninh Binh/Cat Ba, Siem Reap, Phnom Penh, Chau Doc/Can Tho), popup con datos correctos, favorito persistiendo en `DB.placeState`, y "cerca de mí" calculando distancias reales correctas (probado con una posición simulada en Hoan Kiem: Catedral de San José a 190 m, coincide con la realidad).

**Pendiente:** los 3 sitios sin coordenadas; revisar visualmente si algún pin quedó mal posicionado que el filtro automático no pillara (el umbral de 60 km no detecta errores "dentro" del radio de la ciudad, solo los que caen fuera).

**Archivos:** `js/data.js` (DATA_VERSION 48→49, 125 sitios con `lat`/`lng`, `placeState: {}` nuevo), `js/app.js` (`renderMap`, `initFullMap`, `initDayLeaflet`, `PLACE_TYPE_META`, favorito/visitado, cerca de mí — v→130), `css/styles.css` (leyenda, popup, panel de cerca de mí, filtro de mosaicos oscuros — v→72), `index.html`.

---

## 2026-09-30 (continuación) — Tarjetas de info de aeropuerto (pedido explícito, investigado con cuidado)

Primera de las tareas pendientes marcadas como 🔴 explícitas de Marcos: tarjetas de consejos/terminal para los días de aeropuerto, y una de "qué hacer al aterrizar" para el día de llegada a Hanói. Investigado con WebSearch antes de escribir nada de inmigración, tal y como pidió Marcos ("es delicado").

**Barcelona-El Prat (`CITY_INFO`):** confirmado que Shenzhen Airlines opera desde la Terminal 1 (puertas zona D principalmente) — antes el texto solo decía "comprobar bien desde cuál sale", ahora lo dice directamente.

**Shenzhen Bao'an (`CITY_INFO`):** corregido un dato que ya estaba desactualizado — la política de tránsito sin visado no es de 72-144h, subió a **240 horas (10 días)** desde diciembre de 2024, y España está entre los 54 países con acceso. Añadida nota práctica: para la conexión internacional-internacional en la T3 basta con seguir los carteles de "Transfer".

**Llegada a Hanói (notas del día 07-nov, no en `CITY_INFO` porque es específico de ESE día, no de la ciudad en general):** ficha nueva y completa con:
- Terminal T2 (internacional), proceso de inmigración+maletas+aduana (30-60 min)
- **Hallazgo importante de la investigación:** desde junio de 2026 Vietnam exige rellenar la "Vietnam Digital Arrival Card" ONLINE antes de volar (prearrival.immigration.gov.vn, dentro de las 72h antes del vuelo, genera un QR para enseñar en inmigración) — esto es ADEMÁS del eVisa, no lo sustituye. No estaba contemplado en ningún sitio de la app. Añadida también como tarea nueva (`pre3b`, fecha 06-nov, para que les salga de recordatorio el día antes de aterrizar)
- Transporte al centro: distancia (27 km, 35-50 min), opciones con precio (Grab 250-350k VND, taxi oficial 350-450k VND, bus 86 exprés 45k VND/persona) y aviso de la estafa clásica de taxis no oficiales dentro de la terminal

**Nota técnica:** el campo `notes` de cada día en `data.js` se inserta sin escapar en el HTML (a diferencia de `curiosities`/`food` de `CITY_INFO`, que sí pasan por `escHtml()`) — por eso el texto de Barcelona/Shenzhen no lleva markdown (no se renderizaría), mientras que en teoría `notes` sí admitiría etiquetas HTML simples si hiciera falta formatearlo más.

**Verificado en el navegador:** las 3 fichas cargan bien, la tarea nueva aparece en `DB.tasks` (que es una lista separada de `tripNotes.preTripTasks` — ojo, hay dos listas de checklist distintas en la app, no confundirlas).

**Archivos:** `js/data.js` (DATA_VERSION 47→48, día 07-nov y tarea `pre3b`), `js/app.js` (`CITY_INFO` Barcelona/Shenzhen, v→128), `index.html`.

Sources: [Shenzhen Airlines - Aeropuerto de Barcelona - El Prat](https://www.barcelona-airport.com/esp/aerolineas/shenzhen-airlines) · [240-Hour Visa-Free Transit at Shenzhen Baoan Airport](https://www.chinaairlinetravel.com/airport-guide/shenzhen-airport/144hours-visa.html) · [Vietnam Digital Arrival Card guide](https://www.traveloka.com/en-en/explore/tips/vietnam-digital-arrival-card/1007396) · [Noi Bai International Airport Arrival Guide](https://www.vietnamparadisetravel.com/blog/noi-bai-international-airport) · [Hanoi Airport to City: Transport Options & Costs](https://www.hanoitourism.org/hanoi-airport-to-city/)

---

## 2026-09-30 (PC del trabajo) — Reconciliación tras sincronización MEGA con la sesión del PC de casa: 28 fotos rotas encontradas y corregidas

Al retomar la sesión, `git status` mostró que varios archivos (`js/data.js`, `js/app.js`, `css/styles.css`, los `.md` de especificaciones, y 3 imágenes locales borradas) habían cambiado en el disco sin que este PC los hubiera commiteado — la sesión del PC de casa de anoche (29-sep, ver continuaciones 10-16) se sincronizó por MEGA encima del trabajo de este PC. Como `.git` no viaja por MEGA (ver Parte 19 de la Memoria Maestra), el resultado es un archivo de **contenido mezclado**: `git log` de este PC no tiene los commits de casa, pero los ARCHIVOS en disco sí llevan sus cambios, superpuestos a los míos de ayer tarde.

**Verificación exhaustiva antes de commitear nada:**
1. `git diff --numstat` confirmó que `HISTORIAL_DE_CAMBIOS.md` solo tenía inserciones (0 borrados) — su convención de "nunca se borra, se añade arriba" hizo que las dos sesiones convivieran bien ahí. `CONTINUIDAD.md`, `js/app.js` y `js/data.js` sí tenían borrados además de inserciones — contenido realmente divergente, no solo acumulado.
2. Comprobación de claves duplicadas en `WIKI_ARTICLES`: solo 2 duplicados inofensivos (mismo valor en ambas), nada roto por colisión de claves como pasó ayer.
3. **Auditoría completa en vivo (recorrido real por los 25 días, no un script aparte) encontró 28 fichas sin ninguna foto que cargara** (`src` vacío) — causa raíz: el PC de casa **renombró muchas entradas** en su `data.js` (añadiendo sufijos descriptivos, p.ej. `'Calle Trần Phú'` → `'Calle Trần Phú — azoteas y Mot Hoi An'`) y actualizó sus alias de `WIKI_ARTICLES` a juego — pero el `data.js` que llegó a este PC por MEGA se quedó con los nombres CORTOS originales. Los alias con el nombre largo no encontraban su ficha, y viceversa.

**Fix aplicado:** en vez de intentar adivinar o replicar los renombrados del PC de casa (arriesgado sin ver su commit real), se añadieron alias nuevos usando el nombre EXACTO que hay ahora en este `data.js`, reutilizando el mismo destino real que ya tenía la versión renombrada cuando existía uno equivalente (ej. `'Calle Trần Phú'` → `Hội_An`, igual que su `'Calle Trần Phú — azoteas...'` → `Hội_An`). Para las ~5 fichas de contenido totalmente nuevo del PC de casa (Banteay Srey Butterfly Centre, Lotus Silk Farm, Clases de Cocina, Mercado nocturno Son Tra, Aldea de Frescos de Da Nang — extras de Angkor y Da Nang, buen contenido) se buscó foto real en Wikimedia Commons desde cero, verificada a ojo antes de aplicarla (foto real de mariposa del propio Banteay Srey Butterfly Research Center para esa ficha).

**Bug adicional encontrado de paso (no introducido hoy, ya existía en el trabajo del PC de casa):** su alias `'Ruta de playas Cat Co (1, 2 y 3)': 'Cát_Bà_island'` usa el artículo con tildes, que no existe en Wikipedia — el real es `Cat_Ba_Island` (sin tildes). Corregido en la entrada equivalente de este PC; **queda pendiente corregir también la suya** si sigue usando el nombre con sufijo.

**Verificado con recorrido en vivo completo por los 25 días (en 4 tandas para evitar timeouts): 0 imágenes rotas en las 167 fichas del itinerario** (antes de este fix: 27-28 rotas). Sintaxis de ambos archivos comprobada con Node antes de comprometer nada.

**Archivos:** `js/data.js` (DATA_VERSION 46→47), `js/app.js` (v→127), `index.html`.

**Para la próxima sesión del PC de casa:** este commit no desciende de tus commits locales (`4dc5851`...`d48f9a4`) — sigue siendo el mismo problema de siempre, cada PC tiene su propio historial git y solo los ARCHIVOS se sincronizan por MEGA. Cuando retomes, compara tu `git log` con el de aquí antes de asumir cuál versión es la "buena" — ninguna de las dos es más correcta, son cambios en paralelo sobre la misma base.

---

## 2026-09-29 (continuación 16, PC de casa) — Bug estructural de fotos duplicadas encontrado y corregido (27 casos) + fixes de UI varios

**El hallazgo más importante de esta continuación.** Marcos fue navegando la app en vivo (mientras yo trabajaba en otras cosas en paralelo) y fue reportando, uno tras otro, sitios con miniaturas repetidas o directamente incorrectas: la Catedral de San José mostrando la Torre de la Tortuga del Lago Hoan Kiem, la Ciudadela de Thang Long mostrando el logo de un blog, "Lap Khmer" y "Amok" compartiendo foto (y ninguna de las dos su plato real), el Monumento al Pez Basa mostrando un pez de piscifactoría vivo en vez de la escultura, Montaña Sam y Victoria Nui Sam Lodge con la misma foto, Bến Ninh Kieu y su puente con la misma foto, Puente del Dragón/Love Lock Bridge/Mercado nocturno Son Tra los tres pareciendo el mismo puente, y la bahía de Lan Ha compartida por 3 sitios distintos de Cat Ba.

**Causa raíz identificada:** no eran casos aislados. Escribí un script que analiza el objeto `WIKI_ARTICLES` de `app.js` (la tabla que alias cada nombre de sitio a un artículo de Wikipedia para buscar su foto) y encontró que **72 artículos de Wikipedia estaban asignados a 2 o más nombres de sitio distintos** — de esos, cruzando contra los nombres que existen de verdad en el `data.js` actual (muchos eran nombres huérfanos del itinerario viejo, ya no usados, inofensivos), quedaron **15 grupos con dos o más sitios REALES compartiendo la misma foto**, sumando 27 líneas de alias duplicadas. Herencia de cuando se fueron asignando alias uno a uno durante la reescritura del itinerario del 28-sep, sin comprobar si ese artículo de Wikipedia ya estaba en uso por otro sitio.

**Corregido con un script de limpieza automática:** para cada grupo de sitios reales que compartían el mismo artículo, se conserva el alias solo en el primero (el más representativo) y se elimina de los demás — así cada uno cae al siguiente paso de la cadena de resolución (Wikipedia con su propio nombre, o sin foto) en vez de heredar la foto de otro sitio. **27 líneas de alias duplicadas eliminadas.** Además, 3 archivos locales confirmados con contenido erróneo (`catedral_san_jose_hanoi.jpg`, `café_phố_cổ_azotea_secreta_sobre_el_lago.jpg`, `imperial_citadel_of_thăng_long.jpg`) se borraron de `img/places/` tras verificar a ojo que no correspondían al lugar.

**5 fotos nuevas verificadas a ojo y añadidas con foto directa** (para los casos que valían la pena buscar en vez de dejar sin foto): Catedral de San José (real, neogótica), Ciudadela Imperial de Thang Long (puerta Doan Mon), Monumento al Pez Basa (la escultura real, no un pez vivo), Love Lock Bridge Da Nang (foto real del muelle con faroles). "Lap Khmer" se quedó sin foto (no hay ninguna en Commons) y "Amok de pollo o verduras" se renombró a "Amok" a secas, quedándose con la foto real de Fish Amok (la versión con cobertura fotográfica y la más icónica del plato nacional).

**Otros arreglos de UI reportados por Marcos mientras navegaba en vivo:**
- **"🍜 Dónde comer & beber" seguía apareciendo** en la pestaña "Lugares" de cada día pese a que ayer se renombró el título de la pestaña y de la vista previa — quedaba este tercer sitio sin tocar. Ahora dice "🍜 Qué comer" en los tres.
- **Pestaña "Qué comer" oculta en los días de aeropuerto** (Barcelona, Shenzhen) cuando no hay restaurantes registrados — antes se veía la pestaña vacía con "Sin platos registrados para esta zona", ahora directamente no aparece esa pestaña.
- **Corregido el "piquito"** (pequeño triángulo oscuro asomando en la esquina superior izquierda de las tarjetas de bloque en "Días"/"Transportes") — causa: la cabecera del bloque y la lista de días de abajo tenían cada una su propio `border-radius` y se superponían con un margen negativo de 1px, dejando un hueco de subpíxel en la esquina por el que se colaba el fondo. Solución de raíz: el redondeado y el `overflow:hidden` ahora se aplican una sola vez al contenedor `.block-section` que envuelve a ambos, en vez de intentar que coincidan por separado.

**Encontrado (no arreglado en la app, requiere acción de Marcos):** el mapa de la pestaña "Mapa" se veía en blanco. Probado el enlace `myMapsUrl` directamente sin sesión de Google → pide iniciar sesión ("The map you requested is only available to some users"). **El mapa de Google My Maps de Marcos no está compartido en modo público** ("Cualquier usuario con el enlace"), sino en un modo restringido — por eso el iframe embebido no puede cargarlo para nadie que no tenga su sesión de Google. Instrucciones dadas a Marcos: My Maps → mapa "Vietnam" → `⋮` → Compartir → Acceso general → "Cualquier usuario con el enlace" (Lector).

**Pendiente para la próxima sesión:**
- Confirmar con Marcos si ya cambió la visibilidad del mapa y volver a probar el iframe
- Bloque de tarjetas de "info del aeropuerto" (consejos, mapa de terminales si aplica, y para Hanói qué hacer nada más aterrizar) — pedido explícito, sin empezar
- Ampliar "Qué comer" de 2 a 4-5 platos por día donde tenga sentido, investigando en internet además de lo ya puesto — pedido explícito, sin empezar
- Seguir el barrido de fotos: quedan sitios sin revisar visualmente fuera de los que Marcos ha ido reportando en vivo; y de los 72 grupos de alias duplicados originales, quedan ~57 grupos con nombres huérfanos del itinerario viejo — limpiarlos en algún momento no es urgente (no causan bugs visibles, son código muerto) pero ensucian el archivo
- Seguir el criterio de relevancia turística en las listas de Google Maps que quedan: Vietnam Norte-Hanói (terminado el filtrado, falta Ninh Binh y repasar Cat Ba/Vietnam Sur que ya se hicieron en otra sesión con otro método)

**Archivos:** `js/app.js` (27 alias duplicados eliminados, rename "Qué comer" en Lugares, fix tab Qué comer condicional, v→126), `js/data.js` (5 fotos verificadas nuevas, Lap Khmer/Amok renombrado, DATA_VERSION→46), `css/styles.css` (fix border-radius/overflow de `.block-section`, v→70), `img/places/` (3 archivos erróneos borrados), `index.html`.

---

## 2026-09-29 (continuación 15, PC de casa) — Criterio de relevancia turística para las listas de Google Maps + primeros sitios añadidos

**Contexto:** Marcos pidió explícitamente no volcar los ~200 sitios de sus 7 listas de Google Maps tal cual ("muchos son simples lugares que apuntamos y a lo mejor vamos o no"), sino que estableciera yo un criterio de relevancia turística, comparando con webs de viaje, y metiera solo los que de verdad aportan.

**Criterio adoptado:** Google Maps ya da, para cada sitio guardado en una lista, su valoración media y (más importante) **el número de reseñas** — una señal agregada de miles de viajeros reales, equivalente a lo que daría cruzar manualmente contra TripAdvisor/webs de viaje sitio a sitio. Un sitio se considera de interés turístico real si tiene **aprox. ≥150-300 reseñas** (varía según lo nicho de la categoría) y no es ya una entrada distinta de algo que la app cubre con más detalle bajo otro nombre. Sitios con muy pocas reseñas o sin valoración (localidades sueltas, negocios genéricos) se descartan salvo que sean claramente icónicos pese a lo nicho (p.ej. un mercado nocturno pequeño pero único de una ciudad concreta).

**Método:** abrir cada una de las 7 listas compartidas (enlaces en `MEMORIA_MAESTRA.md`, Parte 20) en el navegador — son públicas, no requieren la sesión de Marcos — extraer todos los sitios con su categoría/reseñas, y contrastar nombre por nombre contra lo que ya existe en `data.js` para esa ciudad/día. Solo se procesa lo que no está ya cubierto.

**Lista "Camboya Sur" (10 sitios):** 8/10 ya cubiertos con ficha rica. El puerto internacional ya está referenciado como punto de salida del ferry (transporte, no ficha de sitio). Solo "Toul Tom Poung Evening Market" (4.0, 22 reseñas) se descarta por criterio — muy pocas reseñas, redundante con el Mercado Ruso de día que sí está cubierto.

**Lista "Camboya Norte" (26 sitios, Angkor/Siem Reap):** 23/26 ya cubiertos. 3 huecos reales por encima del umbral, ya identificados como "opcionales" en una sesión anterior pero nunca decididos — decisión tomada hoy, añadidos al día 12-nov (ruta rural hacia Banteay Srei, donde están los tres físicamente):
- **Museo de Minas Terrestres de Camboya** (4.6, 994 reseñas) — foto verificada (Commons, la vitrina de artillería inerte del propio museo)
- **Banteay Srey Butterfly Centre** (4.5, 500 reseñas) — sin foto, verificado que Commons no tiene ninguna imagen real del sitio
- **Lotus Silk Farm** (4.9, 3.949 reseñas — la de más reseñas de las tres) — sin foto, mismo motivo
- Descartada "Artisans Silk Farm" (166 reseñas, redundante con Lotus Silk Farm) y "Preah Dak" (sin reseñas, es una localidad, no un sitio)

**Dos sitios más, ya señalados como pendientes en sesiones anteriores y resueltos hoy con la misma autorización de Marcos:**
- **Santuario de My Son** (ruinas Cham, Patrimonio UNESCO, cerca de Hoi An) — añadido al 20-nov, foto verificada (Commons)
- **Península de Son Tra / Montaña de los Monos** (Da Nang, con la Pagoda Linh Ung y su Buda blanco de 67m) — añadido al 21-nov, foto verificada (Commons) — distinto del "Mercado nocturno Son Tra" que ya existía, mismo nombre de zona pero sitio distinto

Los 5 sitios nuevos verificados en el navegador tras aplicarlos: las 3 fotos nuevas cargan correctamente en las fichas, y los 2 sitios sin foto muestran el placeholder genérico esperado (no rotos, no con foto equivocada).

**Pendiente:** repetir el mismo método (abrir lista → extraer con reseñas → filtrar por el criterio → cruzar contra `data.js`) para las 4 listas grandes que quedan: Vietnam Norte-Hanói (46), Vietnam Centro (62, la más grande — Hoi An/Da Nang/Hue), Vietnam Norte-Ninh Binh (22) y Vietnam Norte-Cat Ba (11)/Vietnam Sur (13, estas dos ya se revisaron a fondo en una sesión anterior, probablemente con menos huecos).

**Archivos:** `js/data.js` (DATA_VERSION 42→43), `index.html` (`data.js?v=43`).

---

## 2026-09-29 (continuación 12, PC de casa) — Contenido de María: Hoi An (clases de cocina, talleres) y Da Nang (mercado nocturno, Aldea de Frescos)

**Contexto:** retomado el trabajo interrumpido de meter el contenido del documento `.odt` de María para los días 19-21 (Hoi An/Da Nang) que quedó pendiente en la continuación 10 al parar para verificar imágenes primero.

**Añadido a 2026-11-20 (Hoi An):**
- **Clases de Cocina**: las dos opciones que describe María (Isla de Thuan Tinh 35€ con mercado+barco+cocina, y "Cocina Tradicional" 34€ con huertos y técnicas de arroz).
- **Talleres Artesanales**: farolillos de cera y el taller con impacto social Reaching Out Vietnam (artesanos con discapacidad, calle Nguyễn Thái Học 103).
- Nota del día actualizada: ya no dice "pendiente: Clases de Cocina, Talleres Artesanales" porque ahora están metidos; se deja solo "Ba Na Hills (ver día 21)" y "Santuario de My Son" como pendientes reales.

**Añadido/enriquecido en 2026-11-21 (Da Nang):**
- **Mercado nocturno Son Tra** y **Love Lock Bridge**: tenían `notes: ''` (sin contenido) — rellenados con el detalle de María (zonas del mercado, horarios, ubicación exacta junto al Puente del Dragón).
- **Aldea de Frescos de Da Nang** (Làng Bích Họa): sitio nuevo, no existía ninguna ficha — barrio de murales a 2 min del hotel LaDa's House.

**Sobre las fotos de estos 5 sitios nuevos/enriquecidos: dejados sin `photo:` a propósito, no es un olvido.** Antes de escribirlas comprobé con un script (mismo método de commons_search que usa la app) qué encontraría el buscador en vivo para "Aldea de Frescos de Da Nang" — solo devuelve PDFs irrelevantes sin ninguna foto real del sitio, ni con el nombre en español ni en inglés. Como `loadWikiPhoto()` en `app.js` (la función que carga la miniatura en la ficha) solo prueba `WIKI_ARTICLES[nombre] → artículo de Wikipedia en inglés`, y no existe artículo para este sitio, el resultado real en la app es que la ficha se queda sin foto (no rota, sin `src`) — mismo comportamiento ya aceptado para otros sitios sin foto confirmada (p.ej. `Mercado de Tan An`, `Mercado de Ba Le`). Poner una `photo:` inventada o mal emparejada habría sido peor que dejarla vacía.

**Evitada una duplicación:** al escribir la ficha de "Calle Trần Phú" y "Night Market" para el 19-nov, comprobé que ya existían fichas equivalentes (con foto y descripción) para el día de llegada 18-nov (`Calle Trần Phú` y `Chợ đêm Hội An (Mercado Nocturno de los Farolillos)`) — retiradas las nuevas del 19-nov para no repetir el mismo sitio en dos días distintos de la ficha "Días".

**Sigue pendiente del documento de María:** el bono de 22 monumentos de Hoi An solo está resumido por categorías (no monumento a monumento — son 22 sitios, la app ya tiene las 5 categorías del bono con foto representativa, decisión de la continuación anterior de no crear 22 fichas individuales); Chau Doc/Can Tho siguen con el contenido resumido que ya tenían (el documento de María es muy breve ahí, no da para más).

**Archivos:** `js/data.js` (DATA_VERSION 39→40), `index.html` (`data.js?v=40`).

---

## 2026-09-29 (continuación 13, PC de casa) — Dos huecos de contenido en Chau Doc rellenados

Revisando el día 17-nov (Chau Doc → Can Tho) encontré dos sitios con `notes: ''` vacío: **Mausoleo de Thoại Ngọc Hầu** y **Victoria Nui Sam Lodge**. Rellenados con una frase factual breve cada uno (mandarín Nguyễn enterrado junto a sus dos esposas a los pies de la Montaña Sam; terraza-mirador de arrozales fronterizos con Camboya). Comprobado también que las 4 opciones nocturnas de Can Tho que lista María (Chợ đêm Đề Thám, Bờ kè Cái Khế, Chợ đêm Ninh Kiều, Chợ đêm Cần Thơ) ya estaban recogidas como nota de texto en el día (decisión de una sesión anterior, razonable dado que se solapan bastante con Bến Ninh Kiều/Ninh Kieu Footbridge que sí tienen ficha propia) — no se ha tocado.

**Archivos:** `js/data.js` (DATA_VERSION 40→41), `index.html` (`data.js?v=41`).

---

## 2026-09-29 (continuación 14, PC de casa) — Barrido final de huecos `notes: ''` en toda la app

Búsqueda de todos los sitios con `notes: ''` (vacío) en el archivo entero, no solo Chau Doc. Encontrados y rellenados 6 más: **Wat Damnak** (Siem Reap, sede de Cambodian Living Arts), **Mercado central Chợ Hội An** (horario de María: abre 06:00, subasta de pescadores 5-7h), **Mercado de pescado de Thanh Ha** (subasta de madrugada 03:00-07:00), **Mercado de Tan An/Tiger Market** y **Mercado de Ba Le** (horarios de María), **Mercado nocturno de Dong Ba** y **Paseo junto al río Perfume** (Hue — María no cubre Hue en su documento, así que estos dos son de conocimiento general, no de su texto). Solo queda un `notes: ''` en todo el archivo: "Cena de comida Khmer", un placeholder genérico de cena que ya tiene foto propia — no aporta rellenarlo.

**Archivos:** `js/data.js` (DATA_VERSION 41→42), `index.html` (`data.js?v=42`).

---

## 2026-09-29 (continuación 11, PC de casa) — CAUSA RAÍZ de los problemas de contraste: dos temas oscuros paralelos

**El hallazgo más importante de estos dos días de arreglos de contraste.** Marcos reportó que el bloque de Transportes "ya no se lee nada" en oscuro pese a que ya se había arreglado ayer (`.tr-inline`, ver continuación del 28-sep). Investigado a fondo: **la app tiene DOS bloques de CSS de tema oscuro totalmente independientes**:
1. `html[data-theme="dark"] { ... }` — el bloque donde se han ido añadiendo TODOS los arreglos de contraste de esta sesión y la de ayer. Solo se activa si el usuario ha tocado el interruptor de tema DENTRO de la app.
2. `@media (prefers-color-scheme: dark) { ... }` — un bloque paralelo, con las mismas variables pero **ninguno de los arreglos de componentes** (`.tr-inline`, `.docs-hint`, `.lugar-tips`, `.currency-*`, etc.), que se activa automáticamente si el sistema operativo/navegador está en modo oscuro **y el usuario nunca ha tocado el interruptor de la app**.

`initTheme()` en `js/app.js` solo fijaba `data-theme` en `<html>` si había una preferencia guardada en `localStorage` — si no (caso "auto", el que tiene cualquiera que no haya tocado el interruptor nunca, muy probablemente el caso de Marcos en el navegador/móvil que estaba mirando), `data-theme` se quedaba sin fijar y el navegador usaba el bloque `@media`, **desactualizado desde el primer arreglo de contraste que se hizo**. Esto explica por qué tantos arreglos de estos dos días "no se notaban" para Marcos pese a estar bien hechos y verificados en el navegador de pruebas (que si tenía data-theme explícito).

**Corregido de raíz:** `initTheme()` ahora SIEMPRE fija un `data-theme` explícito en `<html>`, incluso en modo "auto" — resolviendo `matchMedia('(prefers-color-scheme: dark)')` una vez al cargar y quedándose escuchando cambios del sistema mientras siga en "auto". Así todo el CSS de tema vive en un único sitio (`html[data-theme=...]`) y el bloque `@media` (~150 líneas, líneas 1993-2150 aprox.) queda efectivamente muerto — se ha dejado en el archivo por prudencia (no borrar código sin verificarlo del todo) pero ya no debería activarse nunca.

**Otros arreglos de esta continuación:**
- `DAY_MAP_COORDS` en `app.js` no tenía las ciudades nuevas del itinerario (Barcelona, Shenzhen, Chau Doc, Can Tho, y `'Tam Coc'` suelto) → esos días perdían el embed del My Maps de Marcos y cae a Leaflet. Añadidas las 5 claves que faltaban, confirmado que los 25 días resuelven ya a unas coordenadas.
- 5 fotos verificadas a ojo (descargadas y miradas antes de aplicar) y corregidas por ser iguales entre sitios distintos o directamente incorrectas: `Bayon` (compartía foto con Angkor Thom), `Lago Truc Bach` (compartía con West Lake), `Calle Phan Đình Phùng` (compartía con la Ópera — ahora foto real de la avenida con túnel de árboles), `Chợ Châu Đốc` ×2 (mostraba un mercado de Hong Kong, ahora mercado real de Chau Doc), `El Río Hậu` (mostraba un puente de otra ciudad, ahora una casa flotante real).
- `.block-section-header` (títulos de bloque en la pestaña Días) rediseñado para fundirse visualmente con la tarjeta de la lista de abajo — antes quedaba a medio camino entre texto suelto y tarjeta.
- "Dónde comer" → renombrado a **"Qué comer"** en el resumen y pestaña del día (petición de Marcos: hoy solo hay platos, no restaurantes reales con ubicación; cuando haya info de restaurantes real se añadirá un bloque nuevo "Dónde comer" con sitios identificados en el mapa).

**Pendiente explícito de Marcos, para próximas sesiones:** cuando haya información real de restaurantes (no solo platos típicos), crear un bloque "Dónde comer" separado con restaurantes concretos, identificados también en el mapa. Además, todos los sitios de las listas de Google Maps de Marcos deberían tener su propia ficha (info + imagen) en la app — de momento solo una parte de esas ~200 referencias tiene ficha propia.

**Archivos:** `js/app.js` (fix de tema raíz, `DAY_MAP_COORDS`, 3 alias `WIKI_ARTICLES`, rename "Qué comer", v→123), `css/styles.css` (`.block-section-header`/`.block-days-list`/`.bsh-count` rediseñados, v→69), `js/data.js` (3 `photo` directos, DATA_VERSION→38), `index.html`.

---

## 2026-09-29 (continuación 10, PC de casa) — Mapa sin coordenadas para las ciudades nuevas + 5 fotos verificadas a mano

**Contexto:** Marcos siguió esta misma mañana en otra sesión en el PC del trabajo (ver el bloque `## 👉 LEE ESTO PRIMERO` de `CONTINUIDAD.md` para el resumen completo de esa sesión). Al volver al PC de casa reportó que el mapa de la pestaña "Mapa" no aparecía en varios días, y pidió explícitamente no parchear solo los ejemplos que él viera sino repetir el proceso completo de la continuación 8 (recolección en vivo + agrupar por foto compartida + verificar a ojo antes de aplicar).

**Bug real de mapa encontrado y corregido:** `DAY_MAP_COORDS` en `js/app.js` (la tabla que decide si se muestra el My Maps embed de Marcos o se cae al Leaflet genérico) seguía con las claves de ciudad de la ruta ANTIGUA — nunca se actualizó tras la reescritura del itinerario del 28-sep. Días con ciudades nuevas (Barcelona, Shenzhen, Chau Doc, Can Tho) o con el nombre exacto sin coincidencia (`'Tam Coc'` solo, sin la palabra "Ninh Binh") no encontraban ninguna clave y perdían el mapa por completo. Añadidas las 5 claves que faltaban — confirmado por script que los 25 días ahora resuelven a unas coordenadas.

**Repetición del proceso de la continuación 8 (recolección en vivo + agrupar por foto compartida):** recolectadas las 157 fotos resueltas de sitios/restaurantes existentes (antes de añadir el contenido nuevo de María) y agrupadas por URL compartida entre nombres distintos — 19 grupos encontrados. La mayoría ya eran "genérico-pero-honesto" conocidos de la continuación 8 (mismo país/comida, sin foto específica disponible). **5 casos nuevos verificados a ojo (descargando la imagen y mirándola) y corregidos con foto real y distinta:**

| Sitio | Antes | Después (verificado a ojo) |
|---|---|---|
| `Bayon` | La misma foto que `Angkor Thom (South Gate)` (alias compartido a `Angkor_Thom`) | Alias propio a `Bayon` — foto real de las torres con caras |
| `Lago Truc Bach` | La misma foto que `West Lake (Tây Hồ)` | Alias propio a `Trúc_Bạch_Lake` — foto real del lago con su isla |
| `Calle Phan Đình Phùng` | La misma foto que el Palacio de la Ópera | Foto directa verificada (Commons) — la avenida con túnel de árboles y un ciclista con sombrero cónico, tal cual la describe María |
| `Chợ Châu Đốc` (dos entradas, día 16 y 17) | Foto de un mercado de Hong Kong (`WetmarketHK.jpg` — mal etiquetado en Wikipedia, ni siquiera es de Vietnam) | Foto directa verificada de "Chau Doc Market" en Commons |
| `El Río Hậu: Aldeas Flotantes y Comunidad Cham` | Foto de un puente en Cao Lãnh (ciudad distinta) | Foto directa verificada — casa flotante real en el río, con bandera vietnamita |

**Quedan sin tocar (mismo criterio que la continuación 8, no son fallos):** ~14 grupos más donde el nombre compartido es la misma entidad física (Bến Ninh Kiều/su puente, el mismo mercado mencionado dos días seguidos) o donde no se encontró ninguna foto más específica tras buscar (comida genérica vietnamita/camboyana, marisco, Old Quarter de Hoi An). Pendiente repetir esta misma recolección después de añadir el contenido nuevo de Chau Doc/Can Tho/Hoi An/Da Nang del documento de María.

**Archivos:** `js/app.js` (`DAY_MAP_COORDS`, 3 alias de `WIKI_ARTICLES`, v=122), `js/data.js` (3 campos `photo` directos añadidos, DATA_VERSION 37→38), `index.html`, `.gitignore` (añadido `MEJORAS.lnk`/`MEJORAS.json`, documentados pero no aplicados en el PC de casa).

---

## 2026-09-29 (continuación 9) — Dos fallos más vistos por Marcos: 5 fotos idénticas en Hoi An y 3 círculos vacíos en Inicio

Marcos, mirando la app en directo, encontró dos cosas más que la pasada anterior no cubrió:

**1. "La primero que abro Hoi An la misma imagen 7 veces repetida":** el día 19-nov (Hoi An), las 5 fichas de categorías del bono combinado (Casas Antiguas y Capillas Familiares, Salones de Asambleas Chinos, Museos Históricos, Puentes/Templos/Casas Comunales, Espectáculos/Demostraciones/Tumbas) mostraban todas la misma foto genérica de la ciudad — technically "correcto" según el razonamiento de la continuación 8 (son categorías abstractas del ticket, no sitios físicos), pero **visualmente se ve como un fallo real**, y Marcos tenía razón en señalarlo así. Corregido dándole a cada una una foto real y distinta de un sitio representativo de esa categoría: Casa Tan Ky (casas antiguas), Salón de Fujian (asambleas chinas), fachada del Museo de Hoi An (museos), Templo Quan Cong (puentes/templos), actuación de música tradicional vietnamita (espectáculos).

**2. "En Inicio ya hay dos sin imagen":** en el timeline de zonas de la pantalla de Inicio (los círculos de "Vuelos", "Vietnam Norte", "Angkor & Siem Reap"...), 3 bloques (`Vuelos`, `Delta del Mekong`, `Ninh Binh`) no tenían entrada en `ZONE_META` de `js/app.js` — sin la clave `wiki`, el círculo se quedaba con el color de fondo plano, sin foto, indistinguible de "roto". Bug real, no solo de contenido: los otros 6 bloques sí la tenían. Añadidas las 3 entradas que faltaban: vista aérea del aeropuerto de Barcelona-El Prat (Vuelos), el puente Cao Lãnh sobre el Mekong (Delta del Mekong), barcas entre los karst de Trang An (Ninh Binh).

**Archivos:** `js/data.js` (DATA_VERSION 36), `js/app.js` (`ZONE_META`, v=121), `index.html` (`?v=36`/`?v=121`).

---

## 2026-09-29 (continuación 8) — Auditoría visual real, sitio por sitio, imagen por imagen (pedido explícito tras queja de Marcos)

Marcos, con razón, se quejó de que los scripts anteriores (continuación 6) daban una falsa sensación de "ya está todo revisado" cuando en la práctica seguía encontrando fallos a simple vista (continuación 7) — pidió explícitamente dejar los scripts y mirar la app de verdad, imagen por imagen, "aunque sea 30 minutos". Esta es esa pasada.

**Método:** en vez de reimplementar la lógica de fotos en Node (como en la continuación 6, que resultó insuficiente), se usó el propio código en ejecución de la app — un bucle en la consola del navegador que recorre los 25 días reales vía `navigate('day', ...)`, deja que cargue cada foto con el pipeline real (`loadWikiPhoto`), y recoge el `src` final de cada imagen. Esto da el dato exacto de qué ve un usuario, no una aproximación. Con esos datos se agruparon las fotos que comparten URL entre varios sitios con nombres distintos — la señal más fiable de "aquí hay algo genérico o mal puesto" — y cada caso sospechoso se verificó **visualmente** (descargando la imagen candidata y mirándola) antes de aplicarla, no solo comprobando que "existe".

**Encontrados y corregidos con foto real y verificada a ojo (11 sitios):**
| Sitio | Antes | Después |
|---|---|---|
| `Cementerio City of Ghosts` (Hue) | Foto de la Ciudad Imperial (sitio totalmente distinto) | Foto real del cementerio de An Bang |
| `Amok de pollo o verduras` + `Lap Khmer` + `Cena de comida Khmer` | Foto de un bajorrelieve de piedra del templo Bayon (el artículo "Cambodian_cuisine" de Wikipedia tiene ESA foto de thumbnail — parece una pared, no comida) | Foto real de amok en hoja de plátano (Lap Khmer y Cena de comida Khmer se quedan con esta misma foto como genérico-pero-honesto, no se encontró foto específica de ninguna de las dos) |
| `Khmer BBQ` | Igual bajorrelieve | Foto real de una mesa de BBQ camboyano |
| `Bai Sach Chrouk` | Igual bajorrelieve | Foto real del plato (encontrada por la grafía alternativa "Bay sach chrouk") |
| `Mercado central Chợ Hội An` | Foto genérica de Hội An ciudad (compartida con otros 9 sitios distintos) | Foto real del mercado |
| `Bến Ninh Kiều` + `Ninh Kieu Footbridge` | Foto genérica de Can Tho (compartida con 4 sitios más) | Foto real del muelle/paseo (comparten foto entre sí porque es literalmente el mismo sitio) |
| `Chùa Ông Cần Thơ` | Igual genérica de Can Tho | Foto real del interior del templo chino |
| `Nhà cổ Bình Thủy` | Igual genérica de Can Tho | Foto real de la casa colonial |
| `Thiền viện Trúc Lâm Phương Nam` | Igual genérica de Can Tho | Foto real del monasterio |
| `Templo Bach Ma` (Hanói) | Foto genérica del Old Quarter (compartida con 3 sitios más) | Foto real de la fachada del templo |
| `Lan Ha Bay (crucero...)` | Foto genérica de la bahía (placeholder picsum sin resolver) | Foto real de juncos navegando entre los karst |
| `Cannon Fort` (Cat Ba) | Foto genérica de la isla (compartida con playas) | Foto real de las vistas desde el fuerte |

**Verificación del `Old Quarter Hoi An`/`Chợ đêm Hội An`:** re-confirmado que las 5 fichas "categoría del bono" (Casas Antiguas, Salones Chinos, Museos, Puentes/Templos, Espectáculos) comparten a propósito la foto genérica de Hội An — son literalmente categorías del ticket combinado, no sitios individuales, así que no es un fallo (`js/data.js:505-509`).

**Quedan generic-pero-honestos sin foto específica** (revisado, no se encontró nada mejor en Wikimedia Commons tras buscar): `Mercado de pescado de Thanh Ha`, `Mercado de Tan An (Tiger Market)`, `Mercado de Ba Le` (comparten foto de Hội An ciudad), `Bun Ca`/`Bún Cá Châu Đốc`/`Ốc (caracoles de río)` (genérico de comida vietnamita), `Marisco de Da Nang`/`Marisco de Cat Ba`/`Último marisco en Cat Ba` (genérico de marisco, por diseño — son entradas deliberadamente vagas), `Trekking al pueblo de Viet Hai`/`Ba Trai Dao`/`Ngu Lam Peak` (comparten foto de Lan Ha Bay). Ninguno de estos es una foto **incorrecta** (todas son del país/región correcta), solo no son específicas — nivel de prioridad mucho menor que los 11 corregidos arriba, que sí mostraban algo activamente distinto o ajeno al sitio.

**Confirmado con la misma recolección en vivo:** 0 imágenes rotas (`loaded: false`) en las 157 entradas únicas del itinerario tras el fix (antes de esto, `Phare, The Cambodian Circus` aparecía como rota en una primera pasada — resultó ser un falso positivo del tiempo de espera del propio script de recolección, no un fallo real; verificado por separado con más margen de espera).

**Archivos:** `js/data.js` (DATA_VERSION 35), `index.html` (`?v=35`).

---

## 2026-09-29 (continuación 7) — Marcos revisa la app en vivo: bug de contenido copiado (Old Market/Pub Street) y fotos genéricas repetidas

Marcos pidió ver la app en el navegador para comprobar él mismo si de verdad no había fallos de imágenes (razonable — el script de la continuación 6 solo pilla huecos "duros", como se advirtió). Con capturas del día 10-nov (Hanói → Siem Reap) y del día 14-nov (Phnom Penh) encontró dos problemas reales que el script no detecta porque no son fallos técnicos, son de **contenido y de variedad**:

**1. Bug de contenido real (no solo de foto) — `'Old Market (Phsar Chas)'`:** tenía copy-pasteado literalmente el texto de `'Pub Street'` (notes/description/tips idénticos, hablando de que se corta el tráfico a las 18:00, Angkor Beer, el bar Red Piano de Angelina Jolie…). Un mercado con la ficha de una calle de bares. Reescrita con contenido real y propio: mercado tradicional, producto fresco + ala de souvenirs, consejos de regateo.

**2. Cuatro sitios de un mismo día usando la misma foto genérica de ciudad:** en el día 10-nov, `Wat Preah Prom Rath`, `Old Market`, `Pub Street` y `Siem Reap River` alias-eaban los tres primeros a `Siem_Reap` (foto genérica de la ciudad, repetida) y el cuarto también. Visualmente parecía que la app estuviera rota, aunque técnicamente "cargaban algo". Corregido:
- `Wat Preah Prom Rath`: sin artículo propio en Wikipedia, pero sí fotos reales en Wikimedia Commons — foto directa (`photo:`) de las estatuas del templo.
- `Pub Street`: mismo caso, foto directa de la calle de noche.
- `Old Market (Phsar Chas)`: sí tiene artículo dedicado, mal encontrado antes — alias correcto a `Psar_Chas` ("Old Market (Siem Reap)"), foto real del interior del mercado.
- `Siem Reap River`: artículo dedicado `Siem_Reap_River` con foto real del río (antes usaba el genérico `Siem_Reap`). Además tenía `notes: ''` vacío — se le añadió descripción/tips reales.
- `Wat Damnak y alrededores`: no tenía el problema (ya usaba su propio alias con foto real), confirmado al revisar.

**3. Mismo patrón en comida — `Nom Banh Chok` y `Bai Sach Chrouk`:** ambos aliaseaban a `Cambodian_cuisine` (genérico) porque sus artículos de Wikipedia existen pero sin foto (ya detectado en la auditoría anterior). Encontrada foto real de `Nom Banh Chok` en Wikimedia Commons (búsqueda directa, no vía artículo de Wikipedia) — foto directa añadida. `Bai Sach Chrouk` se queda con el genérico: no se encontró ninguna foto específica en Commons tras buscar.

**Lección de proceso:** el script de verificación (continuación 6) comprueba "¿carga una foto?", no "¿es una foto específica y no genérica?", ni "¿el texto es del sitio correcto?". Estos dos tipos de fallo solo se pillan mirando la app de verdad, como hizo Marcos. Quedan más casos probablemente sin revisar en el resto del itinerario (~150 sitios) — el patrón de "varios sitios seguidos con la misma foto genérica de ciudad" es la señal más fácil de detectar a simple vista si se sigue revisando.

**Archivos:** `js/data.js` (DATA_VERSION 34), `js/app.js` (v=120), `index.html` (`?v=34`/`?v=120`).

---

## 2026-09-29 (continuación 6) — Auditoría sistemática foto↔sitio: script de verificación, 4 huecos reales corregidos

Fase 2 del encargo de Marcos ("analiza sitio por sitio imagen por imagen comida por comida"): en vez de revisar los ~156 sitios/platos del itinerario uno a uno a mano, se escribió un script en Node que replica exactamente la lógica de `loadWikiPhoto()` (mismo orden de prioridad: `photo` directo → `IMAGE_MAP` → imagen local en `img/places/` → alias de `WIKI_ARTICLES` → nombre crudo como artículo) y comprueba, para cada uno de los 156 sitios/restaurantes de `js/data.js`, si termina resolviendo a una imagen real o si cae en el último nivel (usar el propio nombre español/vietnamita como si fuera un slug de Wikipedia — casi garantizado que falla).

**Resultado:** 152 de 156 resuelven bien por alguna de las vías normales (100 con imagen local ya descargada, 20 vía `IMAGE_MAP`, 32 vía alias de Wikipedia con foto confirmada). Solo **4 caían al último nivel** sin alias — de esos, 2 daban 404 limpio (sin foto en absoluto) y, más grave, **1 resolvía "por accidente" a un artículo real pero completamente equivocado**:

| Sitio | Problema | Fix |
|---|---|---|
| `'Night market'` (día 18-nov, Hoi An) | El nombre en inglés genérico coincidía con el artículo real de Wikipedia "Night market" — pero su foto es de **Myeongdong, Seúl (Corea del Sur)**, nada que ver con Hoi An. Además tenía `notes: ''` vacío. | Renombrado a `'Chợ đêm Hội An (Mercado Nocturno de los Farolillos)'`, con descripción/tips del mercado nocturno real de la isleta An Hội; alias nuevo a `Hoi_An_Old_Town` |
| `'Old Quarter Hoi An (paseo introductorio)'` (día 18-nov) | Sin alias, 404 | Alias nuevo a `Hoi_An_Old_Town` — **ojo:** el artículo `Hoi_An` a secas es ahora una página de desambiguación (Wikipedia reorganizó el artículo de la ciudad en 2025), hay que usar `Hoi_An_Old_Town` específicamente |
| `'El Callejón Colectivo Cũ (Cư xá Cũ)'` (día 09-nov, Hanói) | Sin alias, 404. No existe artículo dedicado a los bloques de viviendas comunales de Đống Đa | Alias genérico a `Hanoi` (mejor una foto de la ciudad que ninguna) |
| `'Sitios pendientes del Old Quarter'` (día 29-nov, último día) | Sin alias, 404 (es un texto de resumen, no un sitio real) | Alias a `Old_Quarter,_Hanoi`, coherente con el resto de entradas del Old Quarter |

Verificado en el navegador leyendo `img.src`/`img.dataset.wiki` de cada tarjeta (no solo capturas de pantalla) — las 4 cargan ahora una foto real y correcta.

**Nota de proceso:** el script solo detecta huecos "duros" (sin foto en absoluto o alias mal formado). No detecta un alias que apunte a un artículo real pero semánticamente incorrecto salvo que, como en el caso de "Night market", el nombre del sitio coincida por casualidad con un título real de Wikipedia. Para pillar más casos como ese habría que revisar visualmente foto por foto — quedó descartado por volumen (~350 alias en `WIKI_ARTICLES`), pero si Marcos ve alguna foto que no encaje navegando la app, es la señal de que hay más.

**Archivos:** `js/data.js` (DATA_VERSION 33), `js/app.js` (v=119), `index.html` (`?v=33`/`?v=119`). Script de auditoría en el scratchpad de la sesión (no versionado, reproducible si hace falta).

---

## 2026-09-29 (continuación 5) — Huecos de contenido rellenados: Tra Su, Café Giảng, stubs de Chau Doc

Primera fase del encargo de Marcos ("completa toda la información faltante... analiza sitio por sitio imagen por imagen comida por comida"): antes de la auditoría sistemática de correspondencia foto↔sitio, se rellenaron los huecos de contenido detectados en la ronda anterior.

**Cambios en `js/data.js` (DATA_VERSION 31→32):**
- **Bosque de Tra Su (Cajuput)** — antes solo mencionado en texto libre en `notes` del día 16-nov ("valorar"); ahora es una ficha completa en `places[]` del día 17-nov (Chau Doc → Can Tho), con descripción del humedal de melaleuca y aviso de que compite con el resto del plan de esa mañana.
- **Monumento a la Hamburguesa del Delta** y **Chợ Châu Đốc** (día 16-nov) — tenían `notes: ''` vacío, sin descripción de ningún tipo. Rellenados con descripción + tips.
- **Café Giảng** — el itinerario solo tenía el plato genérico "Cà Phê Trứng" sin identificar el local. Renombrado a `'Café Giảng (Cà Phê Trứng)'` con la historia real (Nguyen Van Giang, ex-barman del Metropole, invento de 1946) y dirección.
- De paso, se enriqueció también `'Bún Chả Hương Liên'` (mismo día, 08-nov) que solo tenía una línea de `notes`.

**Cambios en `js/app.js` (v=117→118) — `WIKI_ARTICLES`:**
- `'Café Giảng (Cà Phê Trứng)'` → `Cà_phê_trứng` (nuevo alias por el renombrado).
- `'Bosque de Tra Su (Cajuput)'` → `Melaleuca_cajuputi` (no hay artículo dedicado a Tra Su con foto; se usa el árbol real que forma el bosque).
- **Bug encontrado y corregido de paso:** `'Monumento a la Hamburguesa del Delta'` y `'Chợ Châu Đốc (Mercado Central de Chau Doc)'` ya tenían alias apuntando a `An_Giang` (foto genérica de un templo, añadida en la auditoría anterior). Al añadir alias más específicos para estas mismas claves quedó una **clave duplicada en el objeto `WIKI_ARTICLES`** — en JS, la última gana, así que las nuevas quedaban silenciosamente ignoradas hasta que se detectó visualmente (ambas fichas mostraban la misma foto de templo, nada que ver con un pez o un mercado). Corregido sustituyendo el valor de las claves ya existentes en vez de añadir duplicados: `Pangasius_bocourti` (foto real de pez basa) y `Wet_market` (mercado genérico, no hay artículo específico de Chợ Châu Đốc con foto). Se aprovechó para aplicar el mismo fix a `'Chợ Châu Đốc en hora punta'` (mismo mercado, día 17-nov).
- Se hizo un barrido de claves duplicadas en todo `WIKI_ARTICLES` (script rápido en Node): 5 duplicados más, todos inofensivos (mismo valor repetido, no hay divergencia) — no se tocaron.

Verificado visualmente en el navegador (servidor local): las 4 fichas nuevas/corregidas cargan foto real y distinta entre sí (pez basa, mercado, bosque verde, foto histórica de Obama/Bourdain en Bún Chả Hương Liên, egg coffee).

**Archivos:** `js/data.js` (DATA_VERSION 32), `js/app.js` (v=118), `index.html` (`?v=32`/`?v=118`).

---

## 2026-09-29 (continuación 4) — Mapa de la app vinculado a las 7 listas de Google Maps

Cierre del tema "los mapas de la app no coinciden con mis mapas": Marcos importó manualmente las 7 listas (siguiendo el método `⋮` → "Volver a importar y combinar" → "Añadir más elementos" → Subir CSV) en las 10 capas de su My Maps ("Vietnam", `mid=194Es7AqKfUlcUO6Jttbp0-7O_fFw3Zk`, el mismo que la app embebe en la pestaña "Mapa"). Se verificó capa por capa (tabla de datos, no solo pines del mapa) hasta confirmar las 10 completas:

| Capa | Sitios nuevos | CSV usado |
|---|---|---|
| Hanoi | 45 | `01_Hanoi.csv` |
| Ninh Binh | 22 | `04_Ninh_Binh.csv` |
| Lan Ha Bay | 11 | `03_Cat_Ba.csv` (la lista original juntaba Cat Ba + Lan Ha Bay) |
| Cat Ba | 11 | `03_Cat_Ba.csv` (mismo archivo, en la otra capa) |
| Hue | 17 | `02c_Hue.csv` |
| Da Nang | 12 | `02b_Da_Nang.csv` |
| Hoi An | 33 | `02a_Hoi_An.csv` |
| Siem Reap | 26 | `06_Camboya_Norte.csv` |
| Phnom Penh | 10 | `07_Camboya_Sur.csv` |
| Koh Rong Sanloem *(nombre desactualizado — el contenido real es Chau Doc/Can Tho, Delta del Mekong)* | 13 | `05_Vietnam_Sur.csv` |

**Nota sobre `02_Vietnam_Centro.csv`:** el CSV original juntaba Hoi An+Da Nang+Hue (62 sitios) en un solo archivo, pero el mapa de Marcos tiene esas 3 como capas separadas — no coincidía. Se dividió en `02a_Hoi_An.csv` (33), `02b_Da_Nang.csv` (12) y `02c_Hue.csv` (17); el combinado se borró.

**Intento fallido documentado (para no repetirlo):** antes de que Marcos lo hiciera manualmente, se intentó automatizar la importación vía Claude para Chrome usando Google Sheets como intermediario (para evitar el diálogo nativo de archivo). La pestaña de Sheets dejó de responder a las capturas de pantalla (aunque `read_page` seguía funcionando) — demasiado arriesgado sin poder verificar visualmente lo que se escribía, así que se abandonó. Quedó una hoja de cálculo sin título vacía en el Drive de Marcos (inofensiva, se puede borrar).

**Archivos:** `02_DESARROLLO/csv_mymaps/` (7 CSV finales: `01_Hanoi`, `02a_Hoi_An`, `02b_Da_Nang`, `02c_Hue`, `03_Cat_Ba`, `04_Ninh_Binh`, `05_Vietnam_Sur`, `06_Camboya_Norte`, `07_Camboya_Sur` — 9 archivos para las 10 capas). No versionados en git (excluidos junto con `02_DESARROLLO/`).

---

## 2026-09-29 (continuación 3) — Auditoría de fotos completada: restaurantes y platos

Segunda mitad de la auditoría pedida por Marcos ("sitio por sitio, comida por comida") — la primera mitad (sitios, commit `942cd7d`) ya estaba hecha; esta cubre los 38 restaurantes/platos del itinerario.

**Resultado (commit `2230a20`):** 23 alias nuevos en `WIKI_ARTICLES`, cada uno verificado dos veces (existe + tiene foto real) contra la API de Wikipedia antes de darlo por bueno. Mismo patrón de bug que en los sitios: varios platos solo tenían alias para su forma "con paréntesis" (`"Khmer BBQ (última noche en Siem Reap)"`) pero el restaurante en `data.js` usa la forma corta (`"Khmer BBQ"`) — no coincidía nunca.

**Dos hallazgos de bugs preexistentes** (no introducidos hoy, llevaban tiempo así):
- `'Cao Lau'` (sin tilde) nunca coincidía con el nombre real en `data.js`, `'Cao Lầu'` (con tilde) — el plato llevaba toda la vida de la app sin foto pese a tener "alias" en el mapa.
- `'Bai_sach_chrouk'` y `'Nom_banh_chok'` (usados en 5 alias distintos, algunos de antes de esta sesión) resultaron ser artículos de Wikipedia **sin imagen** — pasaban la comprobación de "existe" pero no la de "tiene foto". Sustituidos por `'Cambodian_cuisine'` (con foto real) en los 5 sitios.

Verificado visualmente en el navegador: Phnom Penh (Lap Khmer, Amok), Chau Doc→Can Tho (Pescado de agua dulce, Bún Cá Châu Đốc, Fruta y café en Cai Rang, Hủ Tiếu) y Hoi An (Cao Lầu, Mì Quảng) — todos cargan foto real, ninguno en blanco.

**Auditoría de fotos — estado final:** sitios (`942cd7d`) ✅ + restaurantes (`2230a20`) ✅. Entre las dos, ~78 alias nuevos o corregidos en `WIKI_ARTICLES`. Dado el tamaño del mapa (~350 entradas), no se ha comprobado el 100% una por una — se auditaron sistemáticamente todos los sitios/platos de la reescritura de 25 días (los más propensos a tener huecos) y una muestra representativa se verificó visualmente sin fallos. Si Marcos ve alguna foto en blanco o incorrecta navegando la app, es el mejor momento para decirlo — con el itinerario ya estable, deberían ser casos sueltos, no un problema sistémico.

**Archivos:** `js/app.js` (v=117).

---

## 2026-09-29 (continuación 2) — Días de vuelo: ficha del aeropuerto, no de la ciudad

Marcos avisó: en Barcelona (05-nov) y Shenzhen (06-nov, escala) no hay plan de visitar la ciudad, son puramente días de tránsito — la ficha "Sobre `<ciudad>`" no debía hablar de la ciudad.

**Cambio (commit `7155070`):**
- `day.city` del 05-nov: `'Barcelona'` → `'Aeropuerto de Barcelona-El Prat'`
- `day.city` del 06-nov: `'Barcelona → Shenzhen (en vuelo)'` → `'Aeropuerto de Shenzhen (escala)'` — de paso corrige un bug: con el valor anterior, `_cleanCityName()` (que corta por `→`) devolvía "Barcelona" también para este día, así que la ficha del día 6 mostraba la MISMA información que el día 5 y nunca llegaba a mencionar Shenzhen
- `CITY_INFO`: entrada de Barcelona reescrita para hablar solo del aeropuerto (terminales T1/T2, tránsito); nueva entrada para Shenzhen (tránsito sin visado en China, T3 de Bao'an)

Verificado visualmente: ambas fichas cargan foto real y extracto de Wikipedia del aeropuerto correspondiente.

**Archivos:** `js/data.js` (DATA_VERSION 30→31), `js/app.js` (CITY_INFO, v=116), `index.html`.

---

## 2026-09-29 — Puesta al día tras 3 semanas + primera lista de Google Maps cruzada

**Contexto:** primera sesión en el PC del trabajo desde el 8-sep. Mientras tanto, el 28-sep hubo una sesión maratoniana en el PC de casa (itinerario de 25 días reescrito, ficha de ciudad, decenas de fixes) y el 14/24-sep se desplegó un nuevo sistema de "Mejoras" centralizado en varios proyectos. Nada de esto estaba comprometido en el repo git de este PC.

**Cambio 1 — Puesta al día del repo local:** verificada la app en el navegador (funciona bien, sin errores de JS), comprometido todo el trabajo pendiente del PC de casa (commit `cdff33c`) y el propio del trabajo (migración de Mejoras, commit `0f762d2`). `COORDINACION_SESIONES.md` actualizado — se había quedado desfasado, la sesión del 28-sep no lo tocó pese a decir que sí.

**Cambio 2 — Resuelto el "cabo suelto" del sistema de Mejoras:** es una app centralizada en `00_Guía Apps/Sistema_Mejoras/03_APLICACION/` (`Mejoras.vbs`), compartida por varios proyectos de Marcos. `MEJORAS.lnk` y `01_ESPECIFICACIONES/MEJORAS.json` añadidos a `.gitignore` (herramienta personal). Detectado y documentado por qué el `.lnk` no es portable entre los dos PCs: guarda una ruta absoluta (`C:\Users\mpe.HP2008\...`) que no existe en el otro usuario de Windows — cada PC necesita crear su propio acceso directo.

**Cambio 3 — Las 7 listas de Google Maps de Marcos, cruzadas por completo contra el itinerario:**

*Método:* el scroll automatizado del panel de resultados de Google Maps se resistió incluso en el Chrome real de Marcos con su sesión iniciada (probado con `computer scroll`, `find`+`scroll_to`, tecla End, y hasta pidiéndole a Marcos que scrolleara él mismo — se quedaba a medias, ~19-25 de cada lista). Se probaron 5 exportaciones de Google Takeout sin dar con el checkbox correcto ("Save"/"Guardado" tampoco funcionó). **Lo que sí funcionó:** Marcos usó Claude para Chrome (la extensión, con su sesión real) para abrir cada lista y hacer scroll de verdad hasta el final, y pegó el resultado completo. Las 7 listas confirmadas al 100% (189 sitios en total): Hanói 45/45 (Maps decía 46 pero solo hay 45 reales), Vietnam Centro 62/62, Cat Ba 11/11, Ninh Binh 22/22, Vietnam Sur 13/13, Camboya Norte 26/26, Camboya Sur 10/10.

*Resultado del cruce:*
- **Ninh Binh:** ya estaba muy completo. Solo se añadió una mención a la Pagoda Nhat Tru como tip dentro de la tarjeta de Hoa Lu (commit `07ca429`).
- **Camboya Norte:** el bloque de Angkor (3 días) ya cubría 18 de los ~25 sitios reales. Huecos reales, todos opcionales/menores, dejados para que Marcos decida: Museo de las Minas Terrestres, 2 granjas de seda, Butterfly Centre, Wat Damnak (commit `6ceae6a`).
- **Camboya Sur (Phnom Penh):** 100% ya cubierto, sin cambios.
- **Hanói:** prácticamente el 100% ya cubierto, como tarjeta propia o mencionado en tips de otra tarjeta. Sin cambios de código.
- **Vietnam Centro (Hoi An/Da Nang/Hue):** también muy completo, pero se encontraron 2 huecos reales que sí merecían arreglo (commit `6f225b2`):
  1. **Bug de contenido:** la tarjeta "Old Quarter" de Hoi An (19-nov) tenía la descripción de Hanói copiada por error (calles y foto de Hanói, no de Hoi An). Reescrita con contenido real.
  2. **Chùa Cầu (Puente Japonés)** — el símbolo más icónico de Hoi An (sale en el billete de 20.000 VND) — solo se mencionaba de pasada como referencia de otro puente, nunca tenía ficha propia. Añadida.
  3. **"Tumbas imperiales" en Hue estaba completamente vacío** (`notes: ''`) pese a ser de las visitas más importantes de la ciudad. Sustituido por dos tarjetas reales: Tumba de Tu Duc y Tumba de Minh Mang.
  
  Huecos menores dejados sin tocar (opcionales): Santuario de My Son y Ba Na Hills (ya mencionados como opcionales en notas), península de Son Tra.

**Conclusión general:** de las 189 entradas en las 7 listas de Marcos, la inmensa mayoría (>85%) ya estaban reflejadas en el itinerario de una forma u otra. Los pocos huecos reales encontrados eran sobre todo omisiones puntuales (Chùa Cầu, tumbas de Hue) más que contenido nuevo por descubrir — el trabajo previo de research ya era muy sólido.

---

## 2026-09-29 (continuación) — Auditoría de fotos (sitio por sitio) + intento de vincular los mapas

**Contexto:** Marcos vio en capturas que varios sitios y platos no cargan foto, y pidió una auditoría completa: comprobar sitio por sitio y comida por comida que la foto exista y sea la correcta.

**Diagnóstico:** la app resuelve la foto de cada sitio por coincidencia **exacta de texto** entre el `name` de `data.js` y las claves de `WIKI_ARTICLES` (~275 alias a artículos de Wikipedia, en `js/app.js`). Ese mapa se escribió para el itinerario de 23 días antiguo; con la reescritura a 25 días muchos nombres cambiaron aunque fuera un paréntesis, y dejaron de coincidir — la app cae entonces a una búsqueda "a ciegas" del nombre en Wikipedia, que falla para sitios muy específicos (mercados locales, restaurantes, miradores menores).

**Resultado (commit `942cd7d`):** ~55 alias nuevos o corregidos — ver detalle completo en el mensaje del commit. Cobertura añadida: todo el Delta del Mekong (nuevo, sin ningún alias previo), varios de Hanói, Angkor, y Hoi An/Da Nang/Hue, más los sitios de Cat Ba de hoy. Cada artículo se verificó dos veces contra la API real de Wikipedia (que existe, y que tiene foto — no solo texto) antes de darlo por bueno; se encontraron y evitaron varios casos donde el artículo existe pero no tiene imagen (`Châu_Đốc`) o solo tiene un `.gif` que la app no carga (`Minh_Mạng`). También se corrigió un error propio de nombre exacto ("Tumba de Minh Mang" vs. lo que había escrito mal). Verificado visualmente en el navegador tras el fix.

**Pendiente — todavía no completo:** la auditoría se centró en **sitios** ("Qué ver"). Falta revisar los **restaurantes/platos** de la misma forma (Marcos pidió explícitamente "comida por comida" también) y los días que quedan sin comprobar visualmente uno a uno.

**Intento de vincular el mapa de la app con los mapas guardados de Marcos:** el "Mapa" de la app embebe un único Google My Maps (`mid=194Es7Aq...`) que Marcos edita en su cuenta — no coincide con sus 7 listas guardadas ("de todos modos los mapas de la app no coinciden con mis mapas"). Se generaron 7 CSV (`02_DESARROLLO/csv_mymaps/`, con columna `Location` con pistas de geocodificación) a partir del texto completo de las 7 listas, listos para importarlos como capas nuevas en ese mismo My Maps vía Claude para Chrome (con la sesión real de Marcos, sin pedirle ninguna contraseña). La importación en sí se interrumpió por un fallo transitorio de la plataforma (el clasificador de seguridad dejó de responder durante varios minutos, afectando a todas las herramientas que escriben) — **sigue pendiente**, los CSV ya están listos.

**Archivos:** `js/app.js` (WIKI_ARTICLES, v=115), `02_DESARROLLO/csv_mymaps/*.csv` (nuevo, 7 archivos, ignorados por git — son un intermedio de trabajo).

**Incidencia técnica confirmada:** el panel de resultados de una lista de Google Maps ("Mis mapas") no carga los últimos elementos con scroll normal ni con `find`+`scroll_to` repetido — se quedó en 19 de 22 sitios pese a varios intentos (rueda del ratón, scroll_to sobre el último elemento visible, tecla End). No se encontró la forma de forzar la carga completa esta vez; para las próximas 3 listas (mucho más grandes) puede hacer falta otra estrategia — quizá pedirle a Marcos que exporte la lista, o aceptar la cobertura parcial como aquí.

**Decisión de ritmo respetada:** no se ha hecho `git push` — sigue vigente la decisión de Marcos del 28-sep de esperar ~1 semana antes de publicar.

**Archivos modificados:** `js/data.js` (DATA_VERSION 28→29, tip de Nhat Tru Pagoda), `index.html` (?v=29), `.gitignore`, `01_ESPECIFICACIONES/CONTINUIDAD.md`, `01_ESPECIFICACIONES/COORDINACION_SESIONES.md`.

---

## 2026-09-28 (continuación 3) — Contenido del documento .odt de María (pareja de Marcos)

**Contexto:** Marcos pasó `C:\Users\marco\Downloads\itinerario final V&C.odt`, un documento de investigación muy detallado escrito por su pareja (no es la versión definitiva, seguirá creciendo). Se extrajo el texto (ODT es un zip con `content.xml`) — 1410 líneas, ~158.000 caracteres. Cubre, con un nivel de detalle mucho mayor que cualquier fuente anterior: Hanói (día 1-3), Siem Reap (día 1-3), Phnom Penh (día 1-2), y se queda a medias en Chau Doc/Can Tho/Hoi An/Da Nang (pendiente, la propia María sigue escribiéndolo).

**Cambio:** Reescritas `description`/`tips` de 43 sitios con la información de este documento (mucho más rica y específica que la fuente anterior): las 19 de Hanói días 2-3, las 15 de Siem Reap (incluye Phare Circus, antes solo en el resumen del día), y las 9 de Phnom Penh.

**Hallazgo importante — conflicto de fechas con el Festival del Agua:** el documento de María menciona el Bon Om Touk (Festival del Agua de Camboya), el evento más grande del año en el país (regatas de barcos dragón, desfile lumínico, fuegos artificiales), que cae el **25 de noviembre** en Phnom Penh. Con el itinerario actual, ese día estaréis en Tam Coc/Ninh Binh — os lo perderíais por completo. Añadido como aviso (⚠️) en las notas del día 15-nov (Phnom Penh) para que Marcos lo vea. No se ha tocado la estructura de fechas — es una decisión suya si le importa lo suficiente como para reordenar el viaje.

**Pendiente para próximas sesiones:** procesar el resto del documento (Chau Doc, Can Tho, Hoi An, Da Nang — llega hasta el 21-nov) en cuanto María lo continúe, y luego seguir con las 4 listas grandes de Google Maps que quedaban pendientes (Vietnam Centro, Hanoi, Camboya Norte, Ninh Binh).

**Archivos modificados:** `js/data.js` (DATA_VERSION 27→28).

## 2026-09-28 (continuación 2) — Más platos, integración de Maps y overflow de divisas

**Cambio 1 — "Dónde comer" con varios platos por día:** a petición de Marcos ("si hay varios importantes meter varios"), los 20 días con comida ya rellenada pasan de 1 a 2 platos representativos (p.ej. Hanói: Phở + Bia Hơi un día, Bún Chả + Cà Phê Trứng otro).

**Cambio 2 — Primera pasada de integración con las listas de Google Maps de Marcos:** revisadas por completo las listas "Vietnam Norte - Cat Ba" (11 sitios) y "Vietnam Sur" (13 sitios, Chau Doc/Can Tho) contra el itinerario:
- Cat Ba: añadido "Ba Trai Dao" (isla), único sitio real que faltaba.
- Phnom Penh: ya estaba completo, sin cambios.
- Can Tho: el día 17 solo mencionaba Can Tho en una nota de texto suelta sin sitios propios — convertidos a tarjetas reales (Bến Ninh Kieu, Ninh Kieu Footbridge, Chùa Ông, Nhà cổ Bình Thủy, Thiền viện Trúc Lâm Phương Nam).
- **Pendiente:** las 4 listas grandes (Vietnam Centro 62, Vietnam Norte-Hanoi 46, Camboya Norte 26, Vietnam Norte-Ninh Binh 22) todavía no se han cruzado contra el itinerario — quedan para próximas sesiones.

**Cambio 3 — Bug real: tarjeta de divisas desbordaba (confirmado, no era caché):** medido en el propio DOM — las 3 pastillas VND/KHR/USD necesitaban 371px y solo había 307px disponibles (64px de desbordamiento real). Reducidos padding/gap/tamaño de icono en `.fx-tab` y `.currency-tabs`; confirmado con medición que ya no desborda (307px = 307px).

**Cambio 4 — Variable `--card` nunca se adaptaba al tema oscuro:** usada en 9 sitios (`.currency-card`, `.stat-card` y otras 7 tarjetas) pero solo definida una vez en `:root` (`#ffffff`), nunca dentro de `html[data-theme="dark"]` — esas 9 tarjetas se quedaban blancas siempre, con el mismo problema de fondo que ya se había corregido en otros componentes. Añadida `--card` a los bloques de tema oscuro (`#1a2535`) y claro (`#ffffff`, explícito) igual que ya tienen `--bg`/`--surface`.

**Archivos modificados:** `js/data.js` (v27, más platos y sitios de Can Tho), `css/styles.css` (v66→67: fix overflow divisas, variable `--card` por tema).

## 2026-09-28 (continuación) — Contenido, contraste y ficha "Sobre la ciudad"

**Contexto:** misma sesión que la reescritura del itinerario (ver entrada anterior). Marcos fue probando la app en vivo y reportando problemas según los veía; esta entrada agrupa todo lo que salió de esas pruebas.

**Cambio 1 — Tasas de cambio actualizadas:** `FX_RATES` en `js/app.js` estaba con tasas de hace tiempo. Consultadas tasas actuales (28-sep-2026) por WebSearch: VND 27.000→29.600/€, KHR 4.400→4.630/€, USD 1,08→1,14/€.

**Cambio 2 — "Lo que nos espera" (Home) desactualizado:** era un array hardcodeado en `app.js` (`const highlights = [...]`, no viene de `data.js`) con hitos de la ruta ANTIGUA (Koh Rong, fechas de un itinerario que ya no existe). Reescrito con 7 hitos del itinerario nuevo con sus fechas reales.

**Cambio 3 — Bug real: "países visitados" contaba 7 en vez de 4:** `buildTripStatsHTML()` contaba `[...new Set(trip.days.map(d => d.country))]` sobre el string CRUDO (con emoji y flechas), así que cada día de cruce de frontera ("🇪🇸 España → 🇨🇳 China", "🇰🇭 Camboya → 🇻🇳 Vietnam"...) contaba como un "país" nuevo. Añadida una función `primaryCountry()` que se queda solo con el primer país real del texto — mismo criterio que ya usaba (correctamente) el contador de la portada. Detectado porque Marcos vio "7" y sabía que debían ser 4 (España/China/Vietnam/Camboya).

**Cambio 4 — Contraste de texto ilegible en tema oscuro (bug sistémico):** más de 15 componentes (`.highlight-pill`, `.tr-inline`, `.htl-inline`, `.qa-btn`, `.doc-item2`, `.notes-tab`, `.docs-hint`, `.lugar-tips`, `.day-row`, etc.) tenían `background: white` o un hex claro **hardcodeado**, mientras el texto usaba variables de tema (`var(--text)`) que en oscuro son casi blancas → texto casi invisible sobre fondo casi blanco. Corregido cambiando los fondos base a `var(--surface)` donde no había ya una regla de tema, y añadiendo overrides a `html[data-theme="dark"]` donde el color base debía conservar un matiz (azul/ámbar/morado) en vez de ir neutro. **Lección para el futuro: nunca hardcodear un `background` claro sin comprobar cómo queda combinado con `var(--text...)` en tema oscuro.**

**Cambio 5 — Mini-mapa quitado de la tarjeta de tiempo:** Marcos no quería el mapa de Leaflet embebido en la tarjeta de clima de la portada ("antes estaba mejor"). Eliminados `.wc-map`, `initWeatherMap()` y su llamada; la tarjeta ahora es solo texto, a todo el ancho.

**Cambio 6 — Tarjeta blanca inconsistente en el detalle del día:** `.dsc-transport-card` (la tarjeta "🚆 Transporte" dentro de Resumen) no tenía override de tema oscuro y quedaba blanca rodeando contenido ya oscuro — "llama mucho la atención y no se integra". Añadido `html[data-theme="dark"] .dsc-transport-card { background: var(--surface); }`.

**Cambio 7 — Nueva ficha "Sobre `<ciudad>`" (petición de Marcos):** debajo de "Qué ver" en el resumen de cada día, tarjeta desplegable (colapsada por defecto, toca para abrir) con: 1) historia/contexto general — resumen en español sacado en vivo de Wikipedia (`es.wikipedia.org/api/rest_v1/page/summary/...`), con foto; 2) Curiosidades y 3) Platos típicos — contenido escrito a mano por ciudad (`CITY_INFO` en `app.js`, 11 ciudades: Barcelona, Hanói, Siem Reap, Phnom Penh, Chau Doc, Can Tho, Hoi An, Da Nang, Hue, Tam Coc, Cat Ba), pensado para su estilo de viaje (auténtico, no masificado).

**Cambio 8 — Apartado "Dónde comer" relleno:** estaba vacío casi todos los días (`restaurants: []`). Añadido 1 plato representativo por día (20 de 25 días) usando nombres ya verificados contra Wikipedia cuando existían.

**Cambio 9 — Reutilización de contenido verificado del itinerario anterior:** 65 de los 109 sitios del itinerario nuevo ya existían (con otro nombre a veces) en el itinerario antiguo, con `description`/`tips` escritos a mano y ya probados. En vez de reescribirlos desde cero, se extrajeron del commit `75ce58c` (antes de la reescritura) por nombre exacto y por coincidencia aproximada, y se fusionaron en los sitios nuevos — con sus correspondientes alias en `WIKI_ARTICLES` para que la foto siga resolviendo bien. Quedan ~44 sitios nuevos (Delta del Mekong sobre todo) sin `description`/`tips` largos todavía — usan el resumen breve (`notes`) y la búsqueda en vivo de Wikipedia como ya hacía la app antes.

**Cambio 10 — Bug propio: `_wikiCache`/`_citySummaryCache` sin declarar:** al insertar `CITY_INFO`, el `old_string` del edit se comió por error las dos líneas `const _wikiCache = {}; const _citySummaryCache = {};` sin volver a añadirlas — rompía la carga de TODAS las fotos de sitios (no solo las nuevas) con un `ReferenceError` silencioso. Detectado revisando la consola al verificar la ficha nueva, no porque Marcos lo reportara. Corregido.

**Cambio 11 — Aviso de proceso: `css/styles.css` nunca se versionó en toda la sesión.** Se hicieron ~10 cambios de CSS sin subir el `?v=N` de `index.html` (se quedó en 64 toda la sesión) — el navegador de pruebas servía una versión cacheada vieja de la hoja de estilos, lo que hizo parecer que algunos arreglos "no funcionaban" hasta que se subió a `?v=65` y se comprobó nuevamente. **Regla para el futuro: subir el `?v=N` de `styles.css` en el mismo momento en que se edita el CSS, no solo el de los `.js`.**

**Sobre las imágenes (debate con Marcos en esta sesión):** propuso descargar fotos directamente de Google Maps. Se explicó por qué no — son fotos de usuarios con licencia solo para Google, redistribuirlas sería reutilizar contenido con copyright ajeno sin permiso, independientemente de que el uso sea personal. En su lugar, la vía ya usada por la app (Wikipedia/Wikimedia Commons, licencia libre) es la correcta, y el Cambio 9 de arriba recupera automáticamente muchas fotos ya verificadas por ese camino.

**Archivos modificados:** `js/app.js` (v=103→112: FX_RATES, highlights, bug países, fixes de contraste CSS-adyacentes, mini-mapa quitado, CITY_INFO + ficha desplegable, restaurantes, alias WIKI_ARTICLES, fix `_wikiCache`), `css/styles.css` (v=64→65: fondos claros hardcodeados → `var(--surface)` / overrides oscuro, estilos nuevos de la ficha de ciudad), `js/data.js` (v25→26: 65 sitios con contenido verificado fusionado, restaurantes rellenados).

---

## 2026-09-28 — Itinerario definitivo (25 días) reescrito en data.js

**Cambio:** Marcos pegó el itinerario "casi definitivo" del viaje (vuelos, alojamientos y sitios día a día) y pidió actualizar la app. Se acordó con él un enfoque en dos fases: primero la "columna vertebral" (fechas, ciudades, vuelos, alojamientos, lista de sitios por día con notas breves — sin descripción/tips largos todavía), dejando el contenido rico para próximas sesiones a medida que revise más sitios en Google Maps.

**Motivo:** El itinerario cambió sustancialmente desde la última vez que se tocó la app (ruta completamente distinta desde el día 14: ahora cruza el Mekong en ferry a Chau Doc y Can Tho en vez de ir a Koh Rong; además se añaden 2 días previos de vuelos España→Barcelona→Shenzhen).

**Resultado:**
- `trip.startDate` cambiado de `2026-11-07` a `2026-11-05` (se decidió con Marcos incluir los 2 días de vuelos como parte del viaje en la app) → el viaje pasa de 23 a **25 días**. Subtítulo actualizado.
- El array `days` completo (antes 23 entradas) reescrito de cero con las 25 fechas, ciudades, bloques, vuelos/buses/ferry/tren (con localizador y equipaje de cada tramo), alojamientos y listas de sitios a visitar, siguiendo el itinerario que pegó Marcos. Cada sitio nuevo tiene `name`/`type`/`notes` pero de momento sin `description`/`tips`/`photo` largos (la UI ya tiene fallback para eso — ver hallazgo debajo).
- **Bug encontrado y arreglado (efecto secundario de la reescritura):** el reloj de doble huso horario de la portada mostraba "Barcelona" con la hora de Vietnam (UTC+7), porque `tickDualClock()` en `app.js` cogía el primer día futuro sin distinguir si es un día de vuelo. Arreglado añadiendo bloque `'Vuelos'` a los 2 días de España y haciendo que la función lo salte al buscar la "ciudad destino" (`js/app.js` ~línea 1160).
- **Bug encontrado y arreglado (pre-existente, no introducido hoy):** varias tablas de estilos/etiquetas por `block` en `app.js` (`BLOCK_ZONE`, `ZONE_COLORS`, `ZONE_LABELS`, `HTL_ZONE_COLORS`, `BLOCK_ZONE_COLORS`) tenían claves que **nunca coincidían** con los valores reales de `block` usados en `data.js` (ej. `'Camboya'`/`'Islas'`/`'Cierre'` en las tablas vs. `'Angkor'`/`'Koh Rong'`/`'Phnom Penh'` en los datos) — esto ya hacía que la pestaña "Alojamiento" mostrara la etiqueta genérica "General" para esos bloques, probablemente desde siempre. Añadidas las claves que faltaban (`Angkor`, `Phnom Penh`) a todas esas tablas, más las de los bloques nuevos de hoy (`Vuelos`, `Delta del Mekong`, `Ninh Binh`, `Vuelta al Norte`).
- El bloque `'El Norte'` se usa dos veces en el itinerario nuevo, sin ser contiguo (Hanói días 3-5 y Cat Ba días 22-24 de la app) — esto colapsaba ambos tramos en una sola sección con `[...new Set(...)]`. Se le dio al segundo tramo (Cat Ba) el nombre de bloque distinto `'Vuelta al Norte'` para evitar el bug de agrupación, con su propia entrada de estilo/color (mismo verde-azulado que "El Norte", para mantener la coherencia visual).
- Se creó `.claude/launch.json` en esta carpeta (no existía — otro efecto de que `.claude/` tampoco se sincroniza por MEGA, ver Parte 19 de `MEMORIA_MAESTRA.md`) para poder arrancar el servidor local de pruebas.
- Verificado en el navegador (servidor local): las 25 fechas, el reloj de doble huso, la pestaña "Días"/"Transportes"/"Alojamiento" y el detalle de un día con sitios sin descripción larga (fallback a "Sin información adicional." funcionando). Sin errores de JS en consola — solo 404 esperados de imágenes locales que aún no existen para los sitios nuevos (se resuelven solas vía Wikipedia en producción).
- **Recopilados pero NO volcados todavía en la app:** Marcos compartió 7 listas de Google Maps con ~190 sitios guardados, organizadas por región y ya alineadas con los bloques del itinerario (ver tabla en `MEMORIA_MAESTRA.md`, Parte 20). Quedan como pool de candidatos para ir decidiendo día a día en próximas sesiones.

**Archivos modificados:** `js/data.js` (reescritura completa de `days`, `startDate`, subtítulo, `DATA_VERSION` 22→24), `js/app.js` (fix reloj + tablas de bloques, v=103→106), `index.html` (versiones), `.claude/launch.json` (nuevo).

---

## 2026-09-08 — Descubierto: dos repos git locales independientes (trabajo + casa) + reconciliación

**Contexto:** esta sesión (PC del trabajo, `C:\Users\mpe.HP2008\...`) investigó por su cuenta, en paralelo y sin saberlo, el mismo problema que la sesión del PC de casa había resuelto poco antes (ver entrada anterior, "Repo git inicializado en local"). Cada sesión llegó a una solución distinta:
- **Esta sesión (trabajo):** clonó el remoto público de GitHub a una carpeta aparte, copió su `.git` (conservando los 3 commits reales) a la carpeta del proyecto, y comprometió encima la reorganización de carpetas + documentación + fixes de mapa/fotos → commit `e67e14c`, descendiente real del remoto `c8d9eb5`.
- **La sesión de casa (antes):** hizo `git init -b main` desde cero → commit `75ce58c`, sin relación con el historial remoto.

**Causa raíz de que esto pasara dos veces:** `.megaignore` en la raíz de MEGA excluye `.git` (y `.claude/`) de la sincronización entre los dos PCs (regla `-:.*`). El resto de archivos sí se sincroniza — de hecho, mientras esta sesión trabajaba, los cambios de documentación de la sesión de casa fueron llegando vía MEGA y se mezclaron sin querer con el commit `e67e14c` (git añadió lo que hubiera en disco en el momento del `git add -A`). Se revisó y corrigió esa mezcla a mano en `MEMORIA_MAESTRA.md`, `CONTINUIDAD.md` y `CLAUDE.md` para que no quedaran referencias cruzadas incoherentes (rutas del otro PC, número de commit del otro repo, etc.).

**Decisión tomada:** mantener el commit `e67e14c` de esta sesión como el que se sube primero (no necesita `--force`), y que el PC de casa resetee su repo contra `origin/main` después del push, en vez de intentar fusionar los dos historiales. Pendiente de que Marcos lo confirme y ejecute (ambos bloqueados por el token de GitHub sin regenerar).

**Otros cambios de esta sesión:**
- Quitado el token de GitHub en texto plano de `CLAUDE.md` (seguía ahí pese a estar marcado como "pendiente quitar" por la sesión de casa)
- Documentada la causa raíz del `.megaignore` de forma permanente en la Parte 19 de `MEMORIA_MAESTRA.md`, explicando que es una característica estructural del setup (no un bug a arreglar una vez) — cualquier sesión futura en cualquiera de los dos PCs debe tenerlo en cuenta
- Guardada esta convención en la memoria persistente de Claude Code (fuera del repo) para que futuras sesiones en el PC del trabajo comprueben cambios del otro PC al empezar, sin que Marcos tenga que pedirlo

---

## 2026-09-07 (continuación) — Repo git inicializado en local + convenciones de sesión

**Cambio 1 — `git init` + primer commit local:** Se confirmó por diff directo contra los raw files de GitHub (`index.html`, `js/data.js`, `js/app.js`) que el remoto (`https://github.com/MarcosPenas/viajes-marcos-mery`, commit `c8d9eb5`) estaba desactualizado respecto al local — no tenía los fixes de mapa/fotos de este mismo día. Se hizo `git init -b main` en la carpeta local (no existía `.git`, ver hallazgo más abajo) y un commit inicial con los 227 archivos activos del código y la documentación.

**Motivo:** Resolver la Parte 19 de `MEMORIA_MAESTRA.md` (repo git ausente) sin arriesgar perder historial — había que comprobar primero si el remoto iba por delante.

**Resultado:** Repo git local con un commit (`75ce58c`), rama `main`, sin `origin` configurado todavía. **Pendiente:** regenerar el token de GitHub (el anterior, `ghp_oyTnVy...`, sigue expuesto en texto plano en `CLAUDE.md` — hay que quitarlo de ahí antes de hacer push) y luego `git remote add origin` + `git push -u origin main --force` (hace falta `--force` o `--allow-unrelated-histories` porque el historial local es nuevo y no desciende del commit remoto).

**Archivos creados:** `.gitignore` (excluye `02_DESARROLLO/`, `*.py`, `sw_files.json`)

---

**Cambio 2 — Permisos del proyecto para reducir prompts:** Se creó `.claude/settings.json` (no existía) con un allowlist de comandos de solo lectura usados con frecuencia en las sesiones recientes de Marcos (en todos sus proyectos): `dotnet build`/`dotnet test`, `tasklist`, y varias herramientas MCP de solo lectura del navegador (`navigate`, `preview_start`, `get_page_text`, `tabs_context`) y de la sesión (`mark_chapter`). Se excluyeron deliberadamente intérpretes (`python`, `py`, `powershell`) y comandos destructivos (`rm`, `mkdir`, `taskkill`) por riesgo de ejecución arbitraria o de borrado.

**Motivo:** Petición explícita de Marcos de reducir interrupciones por permisos.

---

**Cambio 3 — Archivo `Mejoras.txt` creado:** Nuevo archivo en la raíz del proyecto con dos secciones, `PENDIENTES` y `HECHAS`, siguiendo el mismo formato que ya usa en otros proyectos (Monitor, Gestor de Descargas): al aplicar una mejora se mueve de `PENDIENTES` a `HECHAS` con `[COMPLETADO <fecha>]` (o `[DESCARTADO <fecha>]`) y una línea `->` explicando qué se hizo. Marcos borra las entradas de `HECHAS` manualmente cuando quiere.

---

**Convención de sesión adoptada (7-sep-2026):** A partir de ahora, cada cambio que se haga en este proyecto debe quedar documentado de inmediato en `HISTORIAL_DE_CAMBIOS.md` (esta entrada) y en `CONTINUIDAD.md` (estado y tareas pendientes) — no esperar al final de la sesión.

---

## 2026-09-07 — Fix Mapa (Leaflet) + fotos de cabecera + detección de repo git ausente

**Cambio 1 — Mapa en blanco:** El atributo `integrity` del `<script>` de Leaflet en `index.html` tenía un hash SHA-256 corrupto (`sha256-...NV/XN/WLs=` en vez de `sha256-...NV1lvTlZBo=`). Cualquier navegador con Subresource Integrity (todos los modernos) bloqueaba el script, dejando la vista "Mapa" completamente en blanco.

**Motivo:** Error de transcripción del hash en algún momento anterior (no hay registro de cuándo se introdujo). No se detectó porque la Memoria Maestra lo daba por "✅ VALIDADO" sin volver a probarlo.

**Resultado:** Hash corregido a `sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=`, verificado contra la cabecera `content-digest` que devuelve el propio CDN (`curl -sI https://unpkg.com/leaflet@1.9.4/dist/leaflet.js`). No se pudo verificar en vivo dentro del navegador de pruebas de esta sesión (parece interceptar/reescribir el tráfico a CDNs externos) — pendiente de confirmar en un navegador real o en producción.

**Archivos modificados:** `index.html`

---

**Cambio 2 — Fotos de cabecera rotas:** 11 rutas a la carpeta `assets/images/places/` (eliminada en la reorganización del 2-sep-2026, las imágenes viven ahora en `img/places/`) seguían usándose en `CITY_PHOTOS` (objeto de `app.js`, cabecera de cada día para 10 ciudades) y en `coverImage` (portada del viaje, en `data.js`). Todas devolvían 404 y el fondo caía al color liso de respaldo.

**Motivo:** Rutas no actualizadas cuando se movieron las imágenes en la reorganización de carpetas.

**Resultado:** Las 11 rutas sustituidas por sus equivalentes en `img/places/`. Verificado visualmente: portada del viaje (Lan Ha Bay), Día 1 (Hanói) y Día 3 (Cat Ba) muestran su foto correctamente.

**Archivos modificados:** `js/app.js` (CITY_PHOTOS), `js/data.js` (coverImage)

---

**Hallazgo adicional — `DATA_VERSION`:** Al probar el fix de `coverImage`, se descubrió que `js/data.js` tiene una constante interna `DATA_VERSION` que controla si el navegador recarga `DEFAULT_DATA` o sigue usando lo guardado en `localStorage`. Sin subirla, el fix no llega a quien ya haya abierto la app antes (aunque se suba el `?v=N` de index.html). Se subió de 21 a 22. **Nueva regla para el futuro:** cualquier cambio en `DEFAULT_DATA` requiere subir tanto `?v=N` como `DATA_VERSION`.

**Versiones subidas en `index.html`:** `js/app.js` v=102→103, `js/data.js` v=21→22

---

**Hallazgo adicional — repo git ausente:** Se comprobó que la carpeta local `App Viajes Marcos Mery` no tiene `.git` inicializado (`git status` → "not a git repository"), pese a que la documentación asumía que solo faltaba hacer commit+push. Pendiente investigar si se perdió al mover el proyecto a MEGA (2-sep-2026) o si nunca se inicializó en esta ruta. Ver Parte 19 de `MEMORIA_MAESTRA.md`.

---

**Hallazgo adicional — datos personales:** Se revisó `js/data.js` buscando la clave `EMERGENCY_DATA` mencionada en `CLAUDE.md` — no existe con ese nombre; la clave real es `localEmergency` y solo contiene teléfonos públicos de policía/ambulancia/bomberos de Vietnam y Camboya, más los datos de la embajada de España. No hay pasaportes ni números de seguro médico. Tarea "revisar datos personales" dada por completada.

---

## 2026-09-02 — Reorganización de carpetas

**Cambio:** Reestructuración completa de la carpeta del proyecto según guía de organización de aplicaciones.

**Motivo:** Preparar el proyecto para continuidad en otra cuenta de Claude Code o con otra IA.

**Resultado:**
- `ESPECIFICACIONES/` → renombrada a `01_ESPECIFICACIONES/`
- `_ARCHIVO/` → movida a `02_DESARROLLO/SCRIPTS_OBSOLETOS/`
- `_HERRAMIENTAS/` → movida a `02_DESARROLLO/HERRAMIENTAS_AUDITORIA/`
- `Capturas/` → movida a `02_DESARROLLO/CAPTURAS_Y_RECURSOS_GRAFICOS/`
- `assets/images/places/` → movida a `02_DESARROLLO/IMAGENES_ANTERIORES/`
- Creadas: `00_INSTALACION/`, `02_DESARROLLO/`, `CLAUDE.md`
- Eliminado: `sw_files.json` (archivo temporal)
- Creados: `LEEME_INSTALACION.md`, `CONTINUIDAD.md`, `HISTORIAL_DE_CAMBIOS.md`

**Nota:** El código activo de la app (index.html, css/, js/, img/, sw.js, manifest.json) se mantiene en la raíz del repo — es obligatorio para GitHub Pages.

---

## 2026-07-17 — Generación de Memoria Maestra

**Cambio:** Creación del documento `MEMORIA_MAESTRA.md` con 32 partes + anexos.

**Motivo:** Documentar el proyecto completo para permitir su continuidad en otra cuenta.

**Resultado:** Documento generado en `01_ESPECIFICACIONES/MEMORIA_MAESTRA.md`.

---

## 2026-07-17 — Movimiento del proyecto a nueva ruta

**Cambio:** El proyecto fue movido de `C:\Users\mpe.HP2008\Documents\viajes-marcos-mery` a `C:\Users\mpe.HP2008\Documents\MEGA\08_Scripts\App Viajes Marcos Mery`.

**Motivo:** El usuario quiso organizar el proyecto dentro de su carpeta MEGA/Scripts.

**Resultado:** Todo funcionando. `.claude/launch.json` actualizado con la nueva ruta.

---

## 2026-07-17 — Nuevo icono de la app

**Cambio:** Generación y despliegue de icono personalizado para la PWA.

**Motivo:** El icono genérico no identificaba el viaje. Se generó con IA (ChatGPT/imagen generativa) un icono con mapa Vietnam & Camboya, Angkor Wat, barca junk, palmeras y los nombres "Marcos & Mery".

**Archivos modificados:** `img/icon-192.png`, `img/icon-512.png`, `manifest.json`

**Resultado:** Icono visible en Android al instalar la PWA.

**Fuente de la imagen original:** `02_DESARROLLO/CAPTURAS_Y_RECURSOS_GRAFICOS/ChatGPT Image 29 jun 2026, 11_48_09.png`

---

## 2026-07-xx — Auditoría completa de imágenes (4 pases)

**Cambio:** Descarga, deduplicación y verificación de ~200 imágenes para `img/places/`.

**Motivo:** Las imágenes de Wikipedia en tiempo real son lentas y pueden ser incorrectas. Se descargaron versiones locales para que la app funcione offline.

**Resultado:** ~200 imágenes en `img/places/`, cacheadas en el Service Worker. Quedaron 4 duplicados inofensivos por diseño (dos nombres distintos apuntando a la misma imagen).

**Herramientas usadas:** Scripts Python en `02_DESARROLLO/HERRAMIENTAS_AUDITORIA/` (ya no necesarios para el funcionamiento de la app).

---

## 2026-07-xx — Fix Service Worker (viajes-v1 → viajes-v2)

**Cambio:** Regeneración de `sw.js` con prefijo `/viajes-marcos-mery/` en todos los paths.

**Motivo:** El SW anterior usaba paths desde la raíz (`/index.html`) lo que causaba 404 al usar la app offline, porque GitHub Pages sirve desde `/viajes-marcos-mery/` no desde `/`.

**Resultado:** App funciona offline correctamente.

---

## 2026-07-xx — Fix bottom nav (position:absolute → position:fixed)

**Cambio:** Corrección de CSS en `.bottom-nav`.

**Motivo:** Con `position: absolute` la barra de navegación inferior desaparecía en móvil cuando el contenido era más largo que la pantalla.

**Resultado:** Navegación siempre visible en móvil.

---

## 2026-07-xx — Fix modo claro (textos azules)

**Cambio:** Añadidos overrides CSS `html[data-theme="light"] .elemento { color: #1a202c; }`.

**Motivo:** Muchos elementos usaban `var(--primary)` como color de texto, que es azul marino en modo oscuro y quedaba azul también en modo claro.

**Resultado:** Textos correctamente oscuros en modo claro.
