# Publicar en TikTok desde el agente

## Contenido
1. [El archivo post.json](#1-el-archivo-postjson)
2. [Privacidades](#2-privacidades)
3. [Con Zernio](#3-con-zernio)
4. [Con tu propia app de TikTok](#4-con-tu-propia-app-de-tiktok)
5. [Sin conector](#5-sin-conector)
6. [Errores y qué hacer](#6-errores-y-qué-hacer)

## 1. El archivo post.json

Al revisar con `previa.mjs`, `--ficha` es el `revision.json` que guardó `antes-de-subir` en
`trabajo/<AAAA-MM-DD>-ficha-<tema>/` (si solo tienes `ficha.json`, el script lo revisa igual). Los valores de
privacidad del ejemplo son ilustrativos: en tu archivo van, tal cual, los que devuelva creator-info para tu cuenta.

```json
{
  "cuenta": "@tu.usuario",
  "via": "zernio",
  "modo": "programar",
  "texto": "Descripción con la palabra clave #uno #dos #tres",
  "video": { "archivo": "trabajo/2026-12-14-lote/video-1.mp4", "duracion_s": 42 },
  "opciones_privacidad": ["PUBLIC_TO_EVERYONE", "FOLLOWER_OF_CREATOR", "SELF_ONLY"],
  "privacidad": "PUBLIC_TO_EVERYONE",
  "fecha": "2026-12-15T19:00",
  "zona": "America/Mexico_City",
  "contenido_comercial": { "activo": false, "tu_marca": false, "contenido_de_marca": false },
  "content_preview_confirmed": false,
  "express_consent_given": false,
  "app_auditada": null
}
```

| Campo | Qué va |
|---|---|
| `via` | `zernio`, `api` (tu propia app) o `manual` |
| `modo` | `programar` (con fecha), `borrador` (llega a tu bandeja de TikTok y lo terminas en la app) o `ahora` |
| `opciones_privacidad` | lo que devolvió creator-info, copiado tal cual; no se inventa |
| `privacidad` | la que eligió la persona de esa lista; en `borrador` y `manual` puede ir vacía |
| `fecha` | hora local de la persona, `AAAA-MM-DDTHH:MM` |
| `contenido_comercial.activo` | `true` si promueves tu propio negocio (con `tu_marca`) o si hubo pago, producto regalado o afiliación (con `contenido_de_marca`); `false` si no. Vacío no pasa |
| los dos flags | siempre `false` en el archivo |

## 2. Privacidades

La lista sale siempre de creator-info: es TikTok quien dice qué privacidades tiene esa cuenta. El único valor que
aquí se da por seguro es `SELF_ONLY` («Solo yo»), que es como sale todo lo que publica una app sin auditar. Los demás
de la tabla son un ejemplo de cómo podrían llegar: si creator-info devuelve otros nombres, usa esos y tradúcelos con
palabras simples.

| Valor (ejemplo, confírmalo con creator-info) | Cómo se le dice a la persona |
|---|---|
| `PUBLIC_TO_EVERYONE` | Todos |
| `MUTUAL_FOLLOW_FRIENDS` | Amigos (se siguen mutuamente) |
| `FOLLOWER_OF_CREATOR` | Seguidores |
| `SELF_ONLY` | Solo yo |

Se enseñan solo las que devolvió creator-info, en ese orden, sin marcar ninguna. TikTok pide que la persona elija
a mano y que nada se suba antes de su consentimiento expreso.

## 3. Con Zernio

- Publica videos de 3 segundos a 10 minutos, programa y manda borradores a la bandeja de creador.
- Cada post pide los dos flags de consentimiento en `true` y una privacidad tomada de creator-info. Los pone Claude
  en la llamada, después del «sí»; nunca antes.
- **Privacidad.** En la versión 2, creator-info es la operación `getPublishingLimits` (con `accountId` y
  `mediaType: "video"`); sus valores salen en `privacyLevels`. Una cuenta conectada hace poco entra por la app TikTok
  for Business y para video solo devuelve `PUBLIC_TO_EVERYONE`: dilo antes de preguntar. Si no quiere que salga en
  público, `modo: "borrador"`. En un borrador de video, TikTok solo recibe el video. La descripción, la
  portada, la privacidad, el contenido comercial, la etiqueta de IA y los permisos de comentarios, dúo y pegar los pone
  ella en la app antes de publicar. Dale esa lista, con la descripción lista para copiar, y recuérdale el contenido
  comercial y la etiqueta de IA si aplican.
- **El archivo.** Zernio necesita una dirección de internet, no una ruta de la computadora. Pide un enlace de subida
  (`create_media_upload_link`), la persona suelta ahí el video (dura 30 minutos) y `get_media_upload_link` devuelve la
  `url` que va en `mediaItems`.
- **Los campos de la versión 2** van en `platforms[].platformOptions`, sin guiones bajos. Con guion bajo, Zernio
  rechaza el post con `400 unknown_field`:

| En `post.json` | En la llamada a `create_post` |
|---|---|
| `texto` | `content` |
| `privacidad` | `privacyLevel` |
| `modo: "borrador"` | `draft: true` |
| `fecha` y `zona` | `scheduledFor` y `timezone` (a la altura de `content`); en `borrador` o `ahora`, `publishNow: true` |
| solo `contenido_comercial.tu_marca` | `commercialContentType: "brand_organic"` |
| solo `contenido_comercial.contenido_de_marca` | `commercialContentType: "brand_content"` |
| los dos a la vez | `commercialContentType: "brand_content"`, `brandPartnerPromote: true` e `isBrandOrganicPost: true` |
| etiqueta de IA de la ficha | `videoMadeWithAi: true` |
| los dos flags, después del «sí» | `contentPreviewConfirmed: true` y `expressConsentGiven: true` |

- Comentarios, dúo y pegar quedan permitidos si no se dice otra cosa (`allowComment`, `allowDuet`, `allowStitch`):
  ponlo en la vista previa para que decida.
- El borrador llega a la app del celular: Bandeja de entrada, notificaciones del sistema (no a Perfil, Borradores).
  TikTok acepta 5 borradores pendientes en 24 horas; si no lo ve, que busque ahí antes de mandarlo otra vez.
- `create_post` contesta antes de que TikTok termine. Mira el estado con `get_post`; si dice que no sabe si se publicó,
  que revise su perfil antes de repetir: repetir sube otro video.
- Con una conexión nueva, Zernio deja 15 videos por cuenta en 24 horas. Si te pasas, el post no falla: queda en espera
  (`deferral.reason: "tiktok_daily_cap"` en `get_post`) y sale solo cuando se libera un lugar; no lo mandes otra vez.
  TikTok tiene además su propio tope, sin cifra publicada: si lo pasas, el post falla. La moderación por conector es
  más estricta que en la app: si un video se rechaza, se dice tal cual.
- Si no ves la herramienta por su nombre, búscala con `search_operations`: escribe el nombre exacto
  (`getPublishingLimits`) o una sola palabra en inglés («limits»). Con «publishing limits» no sale nada. Después
  córrela con `call_operation`. La guardia pregunta igual en las dos cuando la operación escribe.

## 4. Con tu propia app de TikTok

Solo si ya tienes una app aprobada en TikTok for Developers. Mientras la app no pase la auditoría, todo lo que
publique sale en «Solo yo» y para pocas cuentas al día, y TikTok no aprueba apps de uso personal. Antes de publicar
se consulta creator-info. Cada token tiene un límite de llamadas por minuto y un tope diario que TikTok no publica:
una llamada, sin reintentos en bucle. La llave se lee de la variable de entorno, nunca se escribe en un archivo.

| Paso | Ruta | ¿La frena la guardia? |
|---|---|---|
| Privacidades y límites de la cuenta | `POST /v2/post/publish/creator_info/query/` | No (es lectura) |
| Publicar directo (después del «sí») | la ruta de publicación directa que diga la documentación vigente de Content Posting (vive bajo `/v2/post/publish/`) | Sí, `tt-api-publicar` |
| Mandar a tu bandeja como borrador (después del «sí») | la ruta de subida a la bandeja que diga la documentación vigente de Content Posting (vive bajo `/v2/post/publish/`) | Sí, `tt-api-publicar` |
| Ver cómo va | `POST /v2/post/publish/status/fetch/` | No (es lectura) |

Todas van a `https://open.tiktokapis.com` con `Authorization: Bearer` y la llave tomada de `TIKTOK_ACCESS_TOKEN` en
el entorno. Los nombres exactos de los campos (privacidad, flags de consentimiento, origen del video) cámbialos
según la documentación vigente de Content Posting
(`https://developers.tiktok.com/doc/content-posting-api-get-started`); si algo no cuadra, para y dilo.

## 5. Sin conector

La lista para subirlo a mano desde la app:
1. Archivo del video y la descripción para copiar (de `palabra-clave`).
2. Privacidad que elegiste.
3. Interruptor de contenido comercial: «Tu marca» si promueves tu negocio; «Contenido de marca» si hubo pago, regalo o
   afiliación.
4. Etiqueta de contenido hecho con IA si el video tiene imágenes realistas generadas.
5. Música: en cuenta de empresa, de la Commercial Music Library.
6. Content Check Lite antes de publicar, si te aparece.

## 6. Errores y qué hacer

| Lo que pasa | Qué haces |
|---|---|
| El conector dice que hay demasiados posts | Paras. Le dices que hay un tope diario y propones otra fecha. |
| Llamadas de más en un minuto | Esperas y lo intentas una sola vez más, con su «sí». |
| Video rechazado por moderación | Lo dices tal cual y mandas a revisar con `antes-de-subir`. |
| Salió en «Solo yo» sin pedirlo | La app propia no está auditada: lo dices y propones Zernio o subirlo a mano. |
| `400 unknown_field` | Un campo va con el nombre viejo (con guion bajo). Usa los de la tabla de la sección 3; no se publicó nada. |
| Métricas en cero al día siguiente | Normal: Zernio tarda de 24 a 48 horas. Se mide con `lectura-semanal` después. |
