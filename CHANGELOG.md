# Cambios

Todo cambio que notes va aquí, en español y en palabras simples. Formato:
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/), versiones [semver](https://semver.org/lang/es/).

## 1.1.0-go.3 — 2026-12-29

### Agregado
- `umbral-de-cobro` y `margen-tienda`: con ellas son 15 skills.
- Conexión opcional con Zernio, en la carpeta de la cuenta.
- `antes-de-subir` revisa si el video promueve a la propia empresa (`promueve_lo_propio`). TikTok pide el aviso «Tu
  marca» también en ese caso; en una cuenta de empresa, si no se decide, no pasa.
- Guía para Marketing completa: primer video paso a paso, conexión, las 15 skills, dinero, prompts listos y preguntas.

### Corregido
- Se decía que TikTok Studio solo guarda 60 días. La Academia de Creadores habla de hasta 365 días por descarga.

## 1.1.0-go.2 — 2026-12-28

### Cambiado
- Servicios externos: no se conectan a las cuentas de la empresa.
- Guía para Marketing: pasos de preparación con la cuenta de la empresa.

## 1.1.0-go.1 — 2026-12-28

Primera versión publicada para Grupo Ortiz.

### Incluye
- La entrevista (`empezar`) y doce skills más: temas, plan de la semana, ganchos, libreto, palabra clave, revisión
  antes de subir, comunidad, lectura de números, retención, evolución, programar a mano y exportar.
- La guardia (`scripts/guardia.mjs`): pide aprobación antes de publicar, contestar o gastar.
- `skills/empezar/references/grupo-ortiz.md`: campos ya resueltos para las cuentas de la empresa.
- `plantilla-agente/.claude/rules/marca-go.md`: reglas de marca que se instalan con cada asistente.
- `docs/GUIA_TikTok_Architect_GO.pdf`: guía para Marketing.

### Configuración
- Sin conectores: los números entran por el export de TikTok Studio.
- Sin enlaces de afiliado ni recomendación de servicios de pago.
- Sin skills de cobro como creador ni de TikTok Shop.
- El marketplace se llama `grupo-ortiz`; el plugin, `tiktok-architect`.
