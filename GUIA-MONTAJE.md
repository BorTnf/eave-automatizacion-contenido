# Guía de montaje — Automatización EAVE en el PC del trabajo

> Esta carpeta contiene todo lo exportable del prototipo (workflows de n8n y de ComfyUI). Todo lo demás — API keys, credenciales, modelos de IA — no se puede copiar tal cual y hay que rehacerlo en el PC del trabajo. Esta guía explica qué instalar y en qué orden.
>
> Esta guía cubre solo el montaje paso a paso. El porqué de cada decisión vive en la bitácora interna del proyecto, que no forma parte de este repositorio.

---

## 1. Cosas que necesito pero NO me puedo llevar

Nada de esto se puede copiar en un USB — hay que generarlo/crearlo de nuevo en el PC del trabajo, con cuentas y credenciales **distintas** a las de casa (decisión ya tomada: no mezclar contenido de pruebas del trabajo con el real de casa).

| Qué | De dónde se saca | Notas |
|---|---|---|
| API key de Anthropic (Claude) | console.anthropic.com/settings/keys | Necesita crédito cargado en la cuenta. |
| Token de conexión de Notion | notion.so → Conexiones (My Integrations) → crear conexión nueva, método "Token de acceso" | Dale acceso a la base de datos duplicada (ver punto 4 más abajo), no a la original. |
| API key de Upload-Post | upload-post.com → crear cuenta gratuita nueva → dashboard | Conectar Instagram/X (u otras) de prueba **del trabajo**, no las mismas cuentas de casa. Plan Free: máx. 2 perfiles conectados, sin TikTok. |
| Modelos de ComfyUI (Flux, LTX-2.3, F5-TTS) | Se descargan de Hugging Face la primera vez que se usan / hay que bajarlos a mano | Pesan varios GB cada uno — mejor descargarlos con conexión buena, no dejarlo para el último momento. |

---

## 2. Cosas a instalar en el PC del trabajo

1. **Node.js** ≥ 22.22 (para n8n).
2. **n8n**: `npm install -g n8n`. No hace falta Docker (así se instaló en el equipo original).
3. **ComfyUI** (versión portable para Windows con NVIDIA, o la que corresponda a la GPU del PC del trabajo).
   - Checkpoint **Flux** (`flux1-dev-fp8.safetensors`) para imagen/carrusel.
   - **LTX-2.3** (22B, fp8) + sus LoRAs (distilled + text-encoder) + modelo de upscaling latente, para vídeo — solo si se quiere tener también el pipeline de vídeo funcionando (pesado, se puede dejar para después).
   - Dependencias de **ComfyUI-F5-TTS** (se instalan solas la primera vez que se ejecuta un nodo F5-TTS, vía ComfyUI-Manager: gradio, audiostretchy, pydub, etc. — puede tardar unos minutos y pedir un reinicio de ComfyUI).
4. **ffmpeg**: `winget install --id Gyan.FFmpeg -e` (o el instalador que corresponda). Apuntar la ruta exacta del `.exe` — hace falta para el nodo Configuración de Flujo de medios.
5. **Comprobar políticas corporativas**: firewall/proxy que pueda bloquear tráfico saliente hacia api.anthropic.com, api.notion.com, api.upload-post.com, o que bloquee instalaciones globales de npm. No se ha verificado todavía (pendiente).

---

## 3. Contenido de esta carpeta

- `n8n-workflows/` — los flujos de n8n, exportados tal cual:
  - `flujo-a-generacion-ideas.json` (genera ideas con Claude)
  - `flujo-medios-generacion-imagen-y-video.json` (genera imagen/vídeo con ComfyUI)
  - `flujo-b-publicacion.json` (publica en redes vía Upload-Post)
  - `flujo-audio-generacion-voz.json` (fase de voz: solo el esqueleto y las notas de diseño, todavía sin construir)
- `comfyui-workflows/` — workflows de ComfyUI en formato UI (los que se abren visualmente en el editor de ComfyUI):
  - `EAVE_F5TTS_voz.json` (generación de voz, fase 2 — todavía no integrada en ningún flujo de n8n)
  - `text-to-image flux.json` y `video_ltx2_3_i2v.json` (workflows de referencia de imagen y vídeo, la base de los que el Flujo de medios construye por API)

**No están aquí** (por lo dicho en el punto 1): las credenciales de n8n (Notion/Anthropic/Upload-Post — cifradas en su base de datos local, no se pueden mover a otra instalación), los modelos de ComfyUI.

---

## 4. Pasos de montaje, en orden

### 4.1 Notion
1. Duplicar la base de datos "Contenido Social (Pipeline)" con otro nombre (ej. "Contenido Social (Pipeline) - Trabajo"), para no mezclar pruebas con el contenido real de casa.
2. Crear una conexión nueva en Notion (token de acceso) y darle acceso a la base de datos duplicada.

### 4.2 n8n
1. Instalar n8n (ver sección 2).
2. Arrancar con `NODES_EXCLUDE=[]` desde el principio (para que el nodo Execute Command —necesario para ffmpeg— esté disponible sin tener que reiniciar luego). En PowerShell:
   ```powershell
   $env:NODES_EXCLUDE='[]'; n8n start
   ```
3. Crear las 3 credenciales en n8n (Credentials → New):
   - **Notion account** (Notion API): pegar el token del punto 4.1.
   - **Anthropic account** (Anthropic): pegar la API key nueva de Anthropic.
   - **Upload-Post account** (Header Auth): Name `Authorization`, Value `Apikey <tu-key-nueva>`.
4. Importar los 3 workflows:
   ```bash
   n8n import:workflow --input="n8n-workflows/flujo-a-generacion-ideas.json"
   n8n import:workflow --input="n8n-workflows/flujo-medios-generacion-imagen-y-video.json"
   n8n import:workflow --input="n8n-workflows/flujo-b-publicacion.json"
   ```
5. En cada workflow importado, abrir los nodos que usan credenciales y volver a seleccionarlas a mano (el `import` no enlaza credenciales de otra instancia automáticamente — hay que apuntarlas tú una vez).
6. En **Flujo A**, nodo "Crear página en Notion": cambiar el "Data Source" para que apunte a la base de datos duplicada del punto 4.1 (no a la original).
7. En **Flujo de medios**, nodo "Buscar ideas pendientes" (y cualquier otro con `dataSourceId`): mismo cambio, apuntar a la base de datos duplicada.
8. En **Flujo de medios**, nodo "Configuración": actualizar las rutas absolutas específicas de este PC:
   - `ffmpegPath` — ruta al `.exe` de ffmpeg instalado en el punto 2.4.
   - `comfyuiOutputDir` — ruta a la carpeta `output` de la instalación de ComfyUI de este PC.
9. En **Flujo B**, nodo "Configuración": `uploadPostUser` con el nombre de perfil que le pongas a la cuenta de Upload-Post del trabajo al conectarla.

### 4.3 ComfyUI
1. Instalar y arrancar ComfyUI.
2. Descargar el checkpoint Flux (y LTX-2.3 si se quiere vídeo) — ver enlaces exactos en la nota "Model Links" del workflow de referencia del usuario, si lo trajiste.
3. Subir `comfyui-workflows/EAVE_F5TTS_voz.json` al userdata de ComfyUI (aparece solo en el panel de Workflows) con:
   ```bash
   curl -X POST "http://127.0.0.1:8188/api/userdata/workflows%2FEAVE_F5TTS_voz.json?overwrite=true" -H "Content-Type: application/json" --data-binary @comfyui-workflows/EAVE_F5TTS_voz.json
   ```
   O simplemente abrirlo a mano en ComfyUI con "Abrir" → seleccionar el archivo.
4. Ejecutar el workflow de F5-TTS una vez con cualquier texto para forzar la instalación de sus dependencias de Python (gradio, audiostretchy, pydub) — la primera vez tarda más y puede pedir reiniciar ComfyUI.

### 4.4 Upload-Post
1. Crear cuenta gratuita en upload-post.com.
2. Conectar las cuentas de redes sociales de prueba **del trabajo** (Instagram y/o X, máx. 2 en el plan Free).
3. Copiar la API key al dashboard → pegarla en la credencial de n8n (paso 4.2.3).

### 4.5 Prueba end-to-end
1. Ejecutar Flujo A manualmente (con un `topic` de prueba) → comprobar que aparecen filas nuevas en la base de datos duplicada de Notion.
2. Ejecutar Flujo de medios → comprobar que genera imagen y las sube a Notion (`status: Revisión`).
3. Aprobar una fila a mano en Notion (`status: Aprobado`).
4. Ejecutar Flujo B → comprobar que publica de verdad en la red conectada y que Notion queda en `status: Publicado`.

---

## 5. Cosas a tener en cuenta

- **Dos instalaciones de n8n independientes**, cada una con su propia base SQLite — no se sincronizan entre sí. Los cambios que hagas en un sitio no aparecen en el otro; si mejoras algo en el trabajo, hay que traer el workflow actualizado de vuelta a casa exportándolo (`n8n export:workflow --id=... --output=...`) y viceversa.
- **n8n tiene que estar arrancado en el momento que quieras ejecutar algo** — no hay disparo automático todavía en ningún sitio (pendiente).
- Si algún día se actualiza un workflow en casa y se quiere llevar la versión nueva al trabajo (o al revés), basta con volver a exportar el JSON actualizado y sobrescribir el de esta carpeta, luego reimportar con `n8n import:workflow` en el otro PC — **pero antes hay que exportar el estado actual de destino primero**, para no perder las credenciales ya seleccionadas ahí (ver el aviso del paso 4.2.4 sobre `import:workflow` y las credenciales).
