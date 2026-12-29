<!-- Copyright (c) 2026 Enrique Rocha (@soyenriquerocha) · tododeia.com -->
# Conectores y llaves

Un conector (servidor MCP: un programa que le da a Claude herramientas para leer o hacer cosas en otro servicio) es
opcional. El agente funciona sin ninguno: los datos entran porque la persona los pega o exporta.

## Cómo entran los datos (en este orden de preferencia)
1. **Lo pega o exporta la persona** (el export de TikTok Studio, una captura, un texto). Gratis, sin llaves.
   Recomiéndalo para el primer agente.
2. **Un conector que ella conecta** con su cuenta (MCP). Cómodo para leer métricas cada semana.
3. **Una API oficial con su propia llave.** Solo si el conector no existe.

Nunca: scraping (un robot que abre la página y copia datos). Ni de TikTok ni de ningún otro sitio.

## Los conectores de TikTok
La ruta por defecto es **ninguno**: la persona exporta de TikTok Studio cada lunes. Solo vías oficiales de TikTok o el
conector que ella conecta con su cuenta.

| Conector | Qué lee o hace | ¿Escribe? (siempre espera «sí» y la guardia lo frena) | Tipo | URL o ruta oficial | Variable de `.env` | De dónde sale la llave |
|---|---|---|---|---|---|---|
| **Export de TikTok Studio** (recomendado para empezar) | Analítica por video (la Academia de Creadores de TikTok dice que hasta 365 días por descarga) y seguidores de hasta un año (edad, género, países, horas activas). Los términos de búsqueda no salen completos: se copian a mano | No | archivo CSV o XLSX, solo desde computadora | `https://www.tiktok.com/tiktokstudio` → Analytics → Export Data | ninguna | No hay llave |
| **Descargar tus datos** | Archivo de la cuenta: perfil, publicaciones, historial de comentarios | No | archivo TXT o JSON (tarda días) | `https://support.tiktok.com/en/account-and-privacy/personalized-ads-and-data/requesting-your-data` | ninguna | En la app: Perfil → Menú → Ajustes y privacidad → Cuenta → Descargar tus datos |
| **Creator Search Insights** | Búsquedas con demanda y pocos videos | No | pegado (la persona copia o hace captura) | En la app, busca «creator search insights» | ninguna | No hay llave |
| **Zernio** (opcional) | Cuentas, posts y su estado, analítica (básica con cualquier cuenta; con conexión por la app TikTok for Business: guardados, alcance, tiempo visto, tasa de finalización, fuentes de tráfico y curva de retención), comentarios y DMs | **Sí**: publica o programa (directo o como borrador), contesta comentarios (es público) y contesta DMs (solo respuestas, solo cuentas de negocio fuera del Espacio Económico Europeo, Suiza y Reino Unido) | `http` | `https://mcp.zernio.com/v2/mcp` | ninguna si firmas con tu cuenta; opcional `ZERNIO_API_KEY` | Firma: al conectar, Claude Code abre el navegador. Llave: `https://zernio.com/dashboard/api-keys` |
| **API oficial de TikTok** (Content Posting y Display), solo con app ya aprobada | Opciones de privacidad de la cuenta, estado de una publicación, perfil, conteos y lista de tus videos públicos (sin retención) | **Sí**: publica o sube como borrador; sin auditoría todo sale en privado | API REST (la llama Claude con curl o un script de la persona) | `https://developers.tiktok.com/doc/content-posting-api-get-started` · `https://developers.tiktok.com/doc/display-api-overview` | `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`, `TIKTOK_ACCESS_TOKEN` | `https://developers.tiktok.com/apps`. TikTok no aprueba apps de uso personal |
| **MCP de anuncios de TikTok for Business** (oficial; no se instala por defecto) | Cuentas publicitarias, reportes, audiencias, creativos | **Sí, gasta dinero**: la guardia lo frena siempre | `http` | `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-layer` | ninguna | Firmas con tu cuenta de TikTok for Business al conectar |
| **TikTok Shop Partner API** (oficial; solo México o España y quien ya es desarrollador; el agente no la usa) | Pedidos, productos, envíos, finanzas | **Sí**: productos, precios, stock, pedidos; la guardia lo frena | API REST | `https://partner.tiktokshop.com/docv2/page/developer-onboarding` | `TIKTOK_SHOP_APP_KEY`, `TIKTOK_SHOP_APP_SECRET` | Partner Center de TikTok Shop; tu tienda autoriza la app |

### Dos formas de conectarlo (elige una, nunca las dos)
**A. Desde su cuenta de Claude (la recomendada).** Sirve en la app y en la terminal, sin archivos ni llaves:
1. Abre su cuenta de Zernio y conecta ahí su TikTok.
2. Abre este enlace con la misma cuenta de Claude que usa en Claude Code; el nombre y la dirección ya vienen puestos:
   https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zernio&connectorUrl=https%3A%2F%2Fmcp.zernio.com%2Fv2%2Fmcp
   Clic en Continue, luego en Add, y en la pantalla de Zernio, Authorize.
3. Al terminar la entrevista y la instalación, cierra Claude Code y lo abre otra vez en su carpeta. Si lo cierra antes,
   no pasa nada: `empezar` retoma donde se quedó.

En este caso **no** escribas `mcpServers`: deja ese campo fuera de `respuestas.json` y pon en `CONECTORES` «Zernio, desde
tu cuenta de Claude» (sin decir que ya está conectado si todavía no ves sus herramientas). Las herramientas llegan con un nombre como `mcp__claude_ai_Zernio…__list_posts`
y la guardia las reconoce igual. Si no aparecen: que `/mcp` lo muestre, que las dos cuentas sean la misma y que no
haya una `ANTHROPIC_API_KEY` activa (con llave, Claude Code no carga los conectores de la cuenta).

Si su plan de Claude es Team o Enterprise, primero un Owner (dueño) de la organización agrega el conector y después
ella lo conecta con su cuenta. Si no se puede, usa la forma B.

**B. En el proyecto, con `.mcp.json`.** Si la forma A no le sirve, o si quiere que solo viva en esta carpeta.
Lo que va en `respuestas.json` → `mcpServers` (el nombre es exactamente `zernio`, porque las reglas
de la guardia lo reconocen así):
```json
{ "mcpServers": { "zernio": { "type": "http", "url": "https://mcp.zernio.com/v2/mcp" } } }
```
Variante con llave, solo para corridas sin persona que **leen** (por ejemplo la revisión semanal programada):
`"zernio": { "type": "http", "url": "https://mcp.zernio.com/v2/mcp", "headers": { "Authorization": "Bearer ${ZERNIO_API_KEY}" } }`.
A mano, lo mismo: `claude mcp add --transport http --scope project zernio https://mcp.zernio.com/v2/mcp`.

Lo que conviene saber (revisado en la documentación de Zernio y de TikTok el 2026-12-28; puede cambiar):
- La versión 2 nombra sus herramientas `list_posts`, `create_post`, `get_post_metrics`, `list_post_comments`; la 1 las
  nombra `posts_list`, `posts_create`. Lo que no está en la lista se busca con `search_operations` y se corre con
  `call_operation` (`operation_id` y `arguments`). No fijes nombres: míralos en la sesión.
- Para subir un archivo de la computadora: `create_media_upload_link` da un enlace de 30 minutos; la persona suelta ahí
  el archivo y `get_media_upload_link` devuelve la dirección que va en el post.
- **Videos en público.** Una conexión nueva de Zernio entra por la app TikTok for Business: ahí un video programado
  solo puede salir en público. Para que no salga en público, se manda como borrador a la bandeja de TikTok.
- La dirección anterior `https://mcp.zernio.com/mcp` sirve la versión 1 hasta el 7 de marzo de 2027; `/v2/mcp` es la
  vigente.
- La analítica completa de Zernio (retención, fuentes de tráfico) pide conectar la cuenta por la app TikTok for
  Business. Llega con 24 a 48 horas de retraso, solo de posts con actividad en los últimos 7 días y sin términos de búsqueda: esos
  salen solo de TikTok Studio.
- Para publicar, TikTok pide que la persona vea la vista previa, elija la privacidad de una lista y dé su
  consentimiento expreso. El agente nunca marca esos avisos por su cuenta: solo después del «sí».
- Costos: en Zernio las primeras 2 cuentas conectadas no se cobran y desde la tercera cobra por mes (visto el
  2026-12-28 en `https://zernio.com/pricing`; di que lo confirme ahí). La API oficial no cobra. El MCP
  de anuncios no cobra por conectarse, pero lo que crea sí gasta presupuesto real.
- Pide exportar de TikTok Studio cada mes y guardar el archivo en el proyecto: cuántos días deja bajar puede cambiar por
  cuenta (la Academia de Creadores dice hasta 365 por descarga; otras páginas hablan de 60).

No entran: la Research API (solo academia y organizaciones sin fines de lucro), la Commercial Content API (solo datos
de la Unión Europea), Composio para TikTok (pide tu propia app de TikTok), Postiz (herramienta de terceros) y
cualquier «MCP de TikTok orgánico» (no existe uno oficial). Nunca: scraping, cookies de sesión ni librerías no
oficiales que se hacen pasar por la app; la guardia los niega siempre.

## En Grupo Ortiz: Zernio es opcional
Antes de ofrecerlo, mira si ya hay herramientas con «zernio» en el nombre en esta sesión. Si las hay, ya está conectado:
dilo, no lo ofrezcas, no escribas `mcpServers` y pon en `CONECTORES` «Zernio, desde tu cuenta de Claude» (si viene del
`.mcp.json` de la carpeta, «Zernio, conectado en este proyecto»).

Si no, ofrece una sola vez, en el mismo mensaje, las dos salidas:
- **Sin conectar** (para empezar): exporta de TikTok Studio cada lunes y sube los videos a mano. En `CONECTORES`:
  «Ninguno: exportas de TikTok Studio cada lunes».
- **Conectar Zernio**: lees sus números, programas videos y mandas las respuestas aprobadas desde aquí.

Al ofrecerlo di siempre: es un servicio externo que recibe permisos sobre la cuenta de TikTok de la empresa; lo decide
quien es responsable de esa cuenta; las primeras 2 cuentas conectadas no se cobran y desde la tercera sí (que lo confirme
en `https://zernio.com/pricing`). La cuenta de Zernio la abre la persona con su correo de la empresa: tú no creas cuentas,
no aceptas permisos por ella y no pides contraseñas. El enlace es `https://zernio.com`, sin códigos de referido.

**Qué forma usar.** La cuenta de Claude es de una organización: con la forma A, un dueño de la organización tiene que
agregar el conector antes. Usa la **forma B** (en el proyecto, `.mcp.json`), que no depende de nadie más. La A solo si
Zernio ya le aparece en su cuenta de Claude. No sugieras ningún otro servicio.

## Cómo se escribe en `respuestas.json`
La clave `mcpServers` va igual que en `.mcp.json`. Reglas que el instalador comprueba por código:
- Cada servidor con `"type"` explícito: `"http"`, `"sse"` o `"stdio"`.
- `http`/`sse` con `"url"` que empieza con `https://`. `stdio` con `"command"`.
- Todo valor en `env` y `headers` lleva `${VARIABLE}`, nunca la llave escrita.
- Si algo en las respuestas parece una llave real, el instalador se niega.

```json
{
  "mcpServers": {
    "ejemplo-http": {
      "type": "http",
      "url": "https://mcp.ejemplo.com/mcp",
      "headers": { "Authorization": "Bearer ${EJEMPLO_API_KEY}" }
    },
    "ejemplo-local": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "paquete-oficial-del-servicio"],
      "env": { "EJEMPLO_TOKEN": "${EJEMPLO_TOKEN}" }
    }
  }
}
```
El instalador agrega a `env.example` cada variable que encuentra (vacía y comentada). La persona copia `env.example`
como `.env` y pone sus llaves ella misma, fuera del chat.

## Lo que dices al ofrecer un conector
- Qué va a poder leer o hacer el agente, en una línea.
- Si puede escribir (publicar, mandar), que eso siempre espera su «sí» y la guardia lo frena si no.
- Cuánto cuesta, solo si lo sabes con fuente y fecha; si no, `s/d` (sin dato) y dónde consultarlo.
- Dónde saca la llave (página oficial) y que la pone en `.env`, nunca en el chat.

## Si la persona pega una llave en el chat
No la repitas. Dile que la cambie en su servicio hoy mismo, que la nueva va solo en `.env`, y sigue sin usarla.
