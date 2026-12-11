# summarizer

Agent skill unificada para generar resúmenes estructurados de cualquier contenido — texto, artículos, documentos, archivos, URLs, videos de YouTube e hilos de Reddit o X/Twitter — detectando automáticamente el tipo de entrada para aplicar el formato adecuado.

## Modos

### Modo Detallado
Para artículos, documentos, texto largo, URLs generales, videos de YouTube y otras redes sociales fuera de Reddit/X.
- **Formato**: **Resumen Breve** (1 párrafo de 3–6 oraciones) + **Puntos Clave** (lista detallada preservando nombres, fechas, cifras y términos técnicos).
- **YouTube**: extrae transcripción y metadatos priorizando los endpoints gratuitos de **Monid** (`sft`: `/free/youtube/transcript` y `/free/youtube/video`), con respaldo en `yt-dlp` y **TinyFish**.
- Responde en español por defecto, salvo indicación explícita.

### Modo Social
Para hilos de **Reddit** o **X/Twitter** (pegados como texto o por URL).
- **Formato estructurado**: Post / Tweet Original, Resumen de comentarios, Puntos de vista destacados (al menos 3 posturas distintas), Tono general y Puntos clave (opcional).
- Extracción de URLs priorizando **Monid**, con respaldo en **TinyFish** y fetch nativo.

## Instalación

### Con `skills` CLI
```bash
npx skills add vmhq/summarizer-skill
```

### Manual (Claude Code / Antigravity / `.agents`)
```bash
git clone https://github.com/vmhq/summarizer-skill.git ~/.agents/skills/summarizer
```

Si usas Claude Code o Antigravity, puedes enlazarla desde tu carpeta de skills:
```bash
ln -s ~/.agents/skills/summarizer ~/.claude/skills/summarizer
```

## Requisitos opcionales

La skill funciona con texto y archivos locales sin dependencias adicionales. Para URLs, videos de YouTube e hilos de Reddit/X aprovecha:
- **MCP de Monid** (incluye endpoints gratuitos bajo `sft` para YouTube, Reddit y X)
- **MCP de TinyFish** (`fetch_content`, `search`, `run_web_automation`)
- **`yt-dlp`** como respaldo local para subtítulos de YouTube
