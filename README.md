# Automatización de contenido para redes sociales con n8n + Claude + Notion + ComfyUI

Prototipo funcional de un pipeline que genera, produce y publica contenido para
redes sociales de forma casi automática, con un paso de revisión humana en medio.
Todo corre en local salvo las llamadas a las APIs de Claude, Notion y Upload-Post.

Este repositorio contiene **los workflows exportados y la guía de montaje**. No es
una aplicación instalable: es la definición de los flujos, para importarlos en tu
propia instancia de n8n y de ComfyUI.

## Cómo funciona

```
Flujo A  ──▶  Notion          ──▶  Flujo Medios  ──▶  Notion       ──▶  Flujo B
(ideas)      status:Pendiente     (imagen/vídeo)     status:Revisión    (publicar)
                                                            │
                                                     revisión humana
                                                     status:Aprobado
```

| Flujo | Fichero | Qué hace |
|---|---|---|
| **A — Generación de ideas** | `n8n-workflows/flujo-a-generacion-ideas.json` | A partir de un briefing (tema, plataformas, prompt de marca) pide a Claude un lote de ideas de post en JSON estricto y escribe una fila por idea en Notion con `status: Pendiente`. |
| **Medios — Imagen y vídeo** | `n8n-workflows/flujo-medios-generacion-imagen-y-video.json` | Coge las filas `Pendiente`, genera la imagen (Flux) o el vídeo (LTX-2.3) en una instancia local de ComfyUI, lo monta con ffmpeg si hace falta, lo sube a Notion con la API de *file uploads* y pasa la fila a `status: Revisión`. |
| **Audio — Voz** | `n8n-workflows/flujo-audio-generacion-voz.json` | **Sin construir.** Solo el esqueleto y las notas de diseño de la fase de voz en off y subtítulos. |
| **B — Publicación** | `n8n-workflows/flujo-b-publicacion.json` | Coge las filas que una persona ha marcado como `Aprobado` y las publica en las redes conectadas a través de Upload-Post, con *polling* del estado, y devuelve a Notion la URL publicada y `status: Publicado`. |

Notion hace de base de datos editorial y de cola de aprobación. Los estados que
usan los flujos son `Pendiente`, `Revisión`, `Aprobado`, `Publicado`, `Error` y
`Rechazado`; ninguna publicación sale sin que alguien haya puesto `Aprobado` a
mano.

`comfyui-workflows/` contiene los workflows de ComfyUI en formato UI: los dos de
referencia de imagen y vídeo (la base de los que el Flujo de medios construye por
API) y el de generación de voz con F5-TTS.

## Requisitos

- **n8n** (probado con la instalación global de npm, sin Docker) y **Node.js ≥ 22.22**.
- **ComfyUI** con GPU, más los checkpoints de Flux y LTX-2.3, si quieres la parte
  de medios. Los modelos pesan varios GB y no están aquí.
- **ffmpeg**, para el montaje de vídeo.
- Cuentas y claves propias de **Anthropic**, **Notion** y **Upload-Post**.

## Montaje

Paso a paso en [`GUIA-MONTAJE.md`](GUIA-MONTAJE.md): qué instalar y en qué orden,
cómo crear la base de datos de Notion y las tres credenciales de n8n, cómo importar
los workflows y qué prueba de extremo a extremo hacer al final. La guía se escribió
para trasladar el prototipo a un segundo equipo, así que sirve igual como
instrucciones de instalación desde cero.

## Sobre las credenciales

**En este repositorio no hay ninguna clave.** Los exports de n8n nunca incluyen el
valor de una credencial —n8n las guarda cifradas en su base de datos local— y solo
llevan una referencia a ella. Además, antes de publicar se han sustituido por
marcadores todos los identificadores de la instalación original:

| Marcador | Qué tienes que poner |
|---|---|
| `TU_NOTION_DATA_SOURCE_ID`, `TU_NOTION_PAGE_ID` | El id de tu base de datos de Notion (más cómodo: reselecciona la base de datos en el nodo desde la interfaz de n8n) |
| `ID_CREDENCIAL_ANTHROPIC`, `ID_CREDENCIAL_NOTION`, `ID_CREDENCIAL_UPLOAD_POST` | Nada a mano: al importar hay que volver a seleccionar cada credencial en su nodo |
| `TU_USUARIO_UPLOAD_POST` | El nombre de perfil de tu cuenta de Upload-Post |
| `C:\RUTA\A\ffmpeg.exe`, `C:\RUTA\A\ComfyUI\output` | Las rutas de tu equipo, en el nodo *Configuración* del Flujo de medios |

Por eso los JSON **no funcionan recién importados**: hay que enlazar credenciales y
rutas una vez, tal como explica la guía.

## Estado

Los flujos A, Medios y B se han ejecutado de extremo a extremo con éxito, con
publicaciones reales en Instagram y X. Pendiente: la fase de audio, el disparo
automático (hoy todo se lanza a mano) y afinar la calidad de los prompts de vídeo.
