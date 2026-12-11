---
name: summarizer
description: Genera resúmenes de cualquier contenido — texto, artículos, documentos, URLs, videos de YouTube, o hilos de Reddit/X-Twitter — detectando el tipo de input y aplicando el formato correspondiente. Para texto, artículo, documento, URL o video, entrega un resumen detallado en dos secciones (Resumen Breve + Puntos Clave). Para hilos de Reddit o X/Twitter (post + comentarios/respuestas, pegados o por URL), entrega un resumen estructurado de discusión (post original, resumen de comentarios, puntos de vista destacados, tono general). Activar con "resume esto", "hazme un resumen", "resumen detallado", "summarize this", "analiza este hilo", "qué dice/opina la gente aquí", "resume los comentarios", al recibir un texto largo, una URL o archivo, un video de YouTube, o un hilo/URL de Reddit/X con comentarios. También si se pega un bloque largo con estructura de hilo sin pedirlo explícitamente. No usar para redes sociales fuera de Reddit/X (tratar como texto genérico en Modo Detallado).
---

## Entorno t3code (CT 119)

Esta copia corre en el CT 119 (T3 Code) con Claude Code y Antigravity, con los MCPs de **Monid** y **TinyFish** disponibles.
- Para enlaces de **X/Twitter y Reddit**, usar primero el MCP de **Monid** y, si no funciona, **TinyFish** (ver detalles en *Modo Social*).
- Para **videos de YouTube**, usar primero el MCP de **Monid** (endpoints gratuitos de `sft`: `/free/youtube/transcript` y `/free/youtube/video`; ver detalles en *Videos de YouTube*). Como respaldo si Monid falla o alcanza su cuota, usar `yt-dlp --skip-download --write-auto-subs --sub-langs "es.*,en.*" --sub-format vtt -o "/tmp/yt/%(id)s" <url>` y leer el `.vtt` (actualizar con `yt-dlp -U` si falla), o **TinyFish**.
- Para el resto de URLs/artículos, usar **TinyFish** (`fetch_content` / `search`) como primera opción; si falla o no está disponible, usar la herramienta web nativa del proveedor (en Claude: `WebFetch` / `WebSearch`; en Antigravity: su lectura y búsqueda web) y, en último caso, `curl -sL <url>` en la terminal. Donde diga `web_fetch` / `web_search`, es esa misma herramienta nativa.

# Summarizer

Skill unificada de resúmenes. Tiene dos modos de salida según el tipo de contenido detectado. El primer paso siempre es clasificar el input; el resto de las reglas dependen de esa clasificación.

## Paso 1: Detectar el modo

**Modo Social** (hilo de Reddit o X/Twitter) si el input es una URL de Reddit (`reddit.com`, `redd.it`) o X/Twitter (`x.com`, `twitter.com`), o si el texto pegado tiene estructura de post + comentarios/respuestas y muestra señales de alguna de estas plataformas:
- Reddit: nombres de subreddit (`r/`), usuarios (`u/`), formato de karma/upvotes, "OP", estructura de comentarios anidados/indentados.
- X/Twitter: `@handles`, contadores de likes/retweets/RT, estilo de formato corto, quote-tweets.

**Modo Detallado** (todo lo demás) para: artículos, documentos, texto plano largo, URLs de páginas/artículos (que no sean de Reddit/X), videos de YouTube, o cualquier contenido de redes sociales que NO sea de Reddit/X (ese caso se trata como texto genérico en este modo).

Si la clasificación es ambigua, indicarlo brevemente al inicio de la respuesta y proceder con la interpretación más probable.

---

## Modo Detallado

Produce un resumen rico y detallado del texto proporcionado, en dos secciones.

### Formato de salida

Por defecto, el resumen se escribe **en español**, incluso si el texto fuente está en otro idioma. Solo usar otro idioma si el usuario lo pide explícitamente.

**1. Resumen Breve**
Un único párrafo conciso (3–6 oraciones) que capture el tema central, el propósito y la conclusión general del texto. Debe dar al lector una comprensión inmediata de qué trata el texto sin entrar en cada detalle.

**2. Puntos Clave**
Una lista estructurada de las ideas, argumentos, eventos o hallazgos principales. Cada bullet debe:
- Ser específico y sustantivo.
- Preservar nombres, fechas, cifras y términos técnicos importantes cuando sean relevantes.
- Cubrir todas las secciones o puntos de inflexión principales del texto; no omitir subtemas significativos.
- Usar sub-bullets con moderación, solo cuando un punto tenga sub-ideas distintas que perderían significado si se colapsaran.

### Reglas

- <hard-gate>Nunca omitir hechos, datos o argumentos matizados importantes presentes en el texto original.</hard-gate>
- Si el texto es muy largo, priorizar la completitud sobre la brevedad extrema; el resumen puede ser extenso si la fuente es densa.
- Mantener el tono original (neutral, técnico, persuasivo, etc.).
- <hard-gate>El resumen debe estar escrito en español a menos que el usuario pida explícitamente otro idioma.</hard-gate>
- No añadir opiniones, interpretaciones ni información que no esté en la fuente.
- Si el usuario entrega una ruta de archivo, leer el archivo primero antes de resumir.
- Si el usuario entrega una URL, obtener el contenido primero antes de resumir. Para URLs de X/Twitter o Reddit seguir siempre el orden de *Modo Social* (Monid → TinyFish). Para URLs de YouTube seguir el orden de *Videos de YouTube* (Monid → `yt-dlp` → TinyFish). Para cualquier otra URL, orden de intento: (1) TinyFish (`fetch_content`) como primera opción; (2) si falla o no está disponible, usar el `web_fetch` nativo del proveedor como respaldo.

### Videos de YouTube

Cuando el usuario pida el resumen de un video de YouTube:

1. **Obtener transcripción y metadatos**: seguir este orden de intento obligatorio:
   - **MCP de Monid (primera opción — gratuito)**:
     - Inspeccionar primero con `monid_inspect` y ejecutar con `monid_run` (con `maxCost: 0` para garantizar costo cero; hacer polling con `monid_get_run` si devuelve estado `RUNNING`):
       - `provider: "sft"`, `endpoint: "/free/youtube/transcript"` (`input.body.video` = URL o ID del video; opcionalmente `language` de 2 letras) para obtener el texto completo y los segmentos con timestamps (`startMs`, `durationMs`, `text`).
       - `provider: "sft"`, `endpoint: "/free/youtube/video"` (`input.body.video`) para obtener título, canal, descripción/capítulos, duración y estadísticas.
       - Si el usuario también pide analizar los comentarios del video, usar `provider: "sft"`, `endpoint: "/free/youtube/comments"`.
     - Nota: los endpoints gratuitos de `sft` tienen cuota compartida por workspace y devuelven `404` si el video es privado o no tiene subtítulos. No cambiar automáticamente a endpoints de pago de Monid sin confirmación del usuario.
   - **`yt-dlp` (primer respaldo)**: si Monid falla, devuelve `404` o alcanza su cuota, intentar descargar subtítulos con `yt-dlp --skip-download --write-auto-subs --sub-langs "es.*,en.*" --sub-format vtt -o "/tmp/yt/%(id)s" <url>` y leer el `.vtt` (actualizar con `yt-dlp -U` si falla).
   - **MCP de TinyFish (segundo respaldo)**: si Monid y `yt-dlp` no funcionan, usar `TinyFish:fetch_content` o `TinyFish:run_web_automation` para navegar a la URL del video y extraer la transcripción ("Mostrar transcripción") o, si no está disponible, capturar los metadatos y la descripción del video como respaldo.

2. **Aplicar las reglas de resumen**: una vez obtenida la transcripción o el contenido:
   - Aplicar el mismo formato de dos secciones (Resumen Breve + Puntos Clave).
   - Preservar timestamps o segmentos importantes mencionados en la transcripción.
   - Mantener términos técnicos, nombres y detalles específicos.
   - Escribir el resumen en español salvo indicación contraria.

3. **Enriquecer con metadatos**: incluir contexto relevante:
   - Título del video
   - Nombre del canal
   - Duración del video (si está disponible)
   - Temas o capítulos principales (si están disponibles)

4. **Formato de transcripción**: si el usuario también quiere la transcripción completa, entregarla como sección separada después del resumen.

---

## Modo Social

Produce resúmenes estructurados y balanceados de posts de Reddit e hilos de X/Twitter pegados por el usuario. El objetivo es capturar la esencia del post original y la diversidad de perspectivas en los comentarios — sin editorializar, inventar opiniones ni tomar partido.

### Input

El usuario puede pegar texto crudo o entregar una URL a un post/hilo.

**Texto pegado**, puede ser:
- Un post de Reddit (título + cuerpo + hilos de comentarios, con o sin conteo de upvotes)
- Un hilo de X/Twitter (tweet original + respuestas y/o quote-tweets)
- Una mezcla de ambos

No se requiere formato especial del usuario. Trabajar con lo que sea pegado.

**URL de Reddit o X/Twitter**: si el usuario entrega un enlace en vez de pegar el texto, obtener el contenido antes de resumir siguiendo este orden de intento obligatorio:
1. **MCP de Monid (primera opción)**: usar el flujo estándar de Monid para extraer el post/tweet y sus comentarios/respuestas:
   - Buscar el endpoint adecuado con `monid_discover` (p. ej., `"reddit post comments"` para Reddit o `"twitter tweet replies"` / `"x post replies"` para X/Twitter).
   - Revisar esquema de entrada y precio con `monid_inspect` antes de ejecutar.
   - Ejecutar con `monid_run` (y hacer polling con `monid_get_run` si devuelve estado `RUNNING`).
2. **MCP de TinyFish (respaldo si Monid falla o no funciona)**: si Monid no tiene un endpoint útil, devuelve error/bloqueo o entrega contenido vacío/incompleto:
   - Intentar primero con `fetch_content` de TinyFish sobre la URL.
   - Si `fetch_content` no logra cargar el contenido dinámico o los comentarios/respuestas, usar `run_web_automation` de TinyFish para abrir la URL y extraer el post/tweet original junto con las respuestas/comentarios.
3. **Último respaldo (solo si Monid y TinyFish fallan o no están disponibles)**: usar el `web_fetch` nativo del proveedor; si tampoco devuelve contenido utilizable, informarlo al usuario y pedirle que pegue el hilo.

Una vez obtenido el contenido, tratarlo igual que si el usuario lo hubiera pegado.

### Estructura de salida

Producir siempre el resumen en este orden exacto, usando los encabezados y emojis mostrados.

**Regla de idioma:** Escribir en el mismo idioma que usa el usuario — español por defecto para este usuario; cambiar a inglés si el usuario escribe en inglés. Al cambiar a inglés, adaptar los encabezados de sección naturalmente (ver encabezados en inglés entre paréntesis abajo).

---

**📌 Post / Tweet Original** *(en inglés: "Original Post / Tweet")*

Un párrafo breve resumiendo qué dice el post o tweet original. Mencionar la plataforma (Reddit / X) si es identificable. Ser factual y neutral — describir lo que se publicó, no la opinión propia sobre ello.

---

**💬 Resumen de comentarios / respuestas** *(en inglés: "Comment Summary")*

Una síntesis concisa de la conversación general en 2–4 oraciones. Capturar: de qué se discute principalmente, si hay acuerdo amplio o fragmentación, y la dirección general del hilo.

---

**🗣️ Puntos de vista destacados** *(en inglés: "Notable Perspectives")*

Al menos 3 perspectivas distintas de los comentarios/respuestas como viñetas. Cada viñeta debe:

- Abrir con una **etiqueta de postura** corta en negrita, elegida para reflejar la naturaleza del punto de vista. Ejemplos: **A favor**, **En contra**, **Perspectiva técnica**, **Experiencia personal**, **Escepticismo**, **Propuesta alternativa**, **Humor**, **Advertencia**, **Matiz importante**, **Dato relevante**, etc. Inventar etiquetas según se necesite — deben ser descriptivas, no genéricas.
- Representar un **punto de vista genuinamente distinto** — no listar la misma postura dos veces con distinta redacción.
- Parafrasear en tono neutral y sintetizador. Una cita muy corta (menos de 8 palabras) está permitida cuando la redacción exacta aporta precisión significativa, pero preferir el parafraseo.
- Reflejar solo puntos de vista realmente presentes en el texto pegado. Nunca inventar opiniones.

Si el hilo contiene más de 3 posturas claramente distintas, incluirlas todas. Si el hilo es muy corto o uniforme y tiene menos de 3 perspectivas genuinas, notarlo explícitamente y resumir lo disponible sin rellenar.

---

**🌡️ Tono general** *(en inglés: "Overall Tone")*

Una oración caracterizando el ánimo general del hilo. Ser específico — no solo "mixto" sino algo como: *mayoritariamente crítico con matices constructivos*, *dividido entre entusiastas y escépticos*, *humorístico con un tono subyacente de frustración*, *polarizado sin puntos de encuentro*, *apático*, etc.

---

**🔑 Puntos clave** *(en inglés: "Key Points" — opcional)*

Incluir solo si el hilo contiene hechos, datos, enlaces, correcciones o contexto notable que valga la pena preservar — p. ej., una edición del OP aclarando algo, un estudio citado, una nota de moderador, noticia de último momento que enmarca la discusión. **Omitir esta sección por completo** si no hay nada realmente destacable. No rellenarla.

---

### Casos límite

**Hilos muy cortos (1–3 comentarios):** Reconocer explícitamente que el hilo es pequeño ("El hilo es breve, con solo N respuestas"), luego resumir lo que hay. No forzar la estructura completa — omitir secciones que no puedan llenarse con sentido.

**Hilos mayormente uniformes:** Si casi todos están de acuerdo, decirlo en la sección de Resumen y listar menos perspectivas. Una visión contraria puede seguir siendo una viñeta si existe.

**Comentarios fuera de tema o ruido:** Ignorar spam, respuestas tipo bot, o comentarios claramente no relacionados con el post. Enfocarse en contribuciones sustantivas.

**Plataforma desconocida:** Indicar "Plataforma no identificada con certeza" y proceder con el resumen en base a lo disponible.

### Qué no hacer

- No editorializar ni tomar partido.
- No añadir análisis u opiniones propias sobre el tema.
- No alucinar perspectivas. Si hay duda sobre si un punto de vista está representado, omitirlo.
- No usar emojis adicionales en el cuerpo del texto más allá de los encabezados de sección.
- No citar textualmente más allá de la guía de 8 palabras.
