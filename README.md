# TikTok Architect en Grupo Ortiz

Plugin de Claude que entrevista a quien lleva una cuenta de TikTok y le arma un asistente en su carpeta: temas, plan
de la semana, ganchos, libretos medidos en segundos, descripción con palabra clave, revisión antes de subir, comentarios,
lectura de números y cuentas para cobrar o vender. Nada se publica, se contesta ni se paga sin un «sí».

Lo usa el equipo de Marketing de Grupo Ortiz en sus cuentas de empresa.

**Guía para Marketing (PDF):** [docs/GUIA_TikTok_Architect_GO.pdf](docs/GUIA_TikTok_Architect_GO.pdf)

## Instalar

Desde Claude, sin terminal: en **Customize > Plugins > Add > Add marketplace** escribe

```
joseaguilar-wq/tiktok-architect-go
```

y luego, en la pestaña Code, **+ > Add plugins > TikTok Architect**. El paso a paso está en la guía.

Con terminal:

```bash
claude plugin marketplace add joseaguilar-wq/tiktok-architect-go
claude plugin install tiktok-architect@grupo-ortiz
```

Requisitos: Claude con la pestaña Code y [Node.js](https://nodejs.org) 20 o más nuevo. Sin Node.js la guardia, el
programa que frena cualquier publicación sin permiso, no corre.

Para empezar, abre la carpeta de la cuenta en Claude y escribe «arma mi agente de TikTok».

## Cómo viene configurado

| Ajuste | Detalle |
|---|---|
| Sin enlaces de referido | El asistente no usa enlaces de afiliado |
| Conexión opcional | Se empieza con el export de TikTok Studio. Zernio se ofrece una vez, como opción, y se conecta en la carpeta (`.mcp.json`) |
| Aviso de «Tu marca» | `antes-de-subir` pide decidir si el video promueve a la empresa y bloquea si falta el aviso de contenido comercial |
| Reglas de marca | Cada asistente se instala con `.claude/rules/marca-go.md` |
| Respuestas ya puestas | País, edad, tipo de cuenta y venta no se preguntan: `skills/empezar/references/grupo-ortiz.md` |

Los programas del plugin (`scripts/`, `hooks/` y los `.mjs` de cada skill) no se conectan a internet ni instalan
dependencias: solo necesitan Node.js.

## Skills

| Lo que dices | Skill |
|---|---|
| «Arma mi agente de TikTok» | `empezar` |
| «Ya no sé de qué hacer videos» | `banco-de-temas` |
| «¿Qué grabo esta semana?» | `lote-semanal` |
| «Dame ganchos para mi próximo video» | `primeros-segundos` |
| «Escríbeme el libreto de este video» | `libreto` |
| «Escríbeme la descripción y los hashtags» | `palabra-clave` |
| «Revisa este TikTok antes de subirlo» | `antes-de-subir` |
| «Acabo de publicar, ayúdame a contestar» | `comunidad` |
| «Revisa mis números de TikTok» | `lectura-semanal` |
| «¿En qué segundo se me va la gente?» | `donde-se-van` |
| «Evoluciona mi agente» | `evolucionar` |
| `/tiktok-architect:programar-video` | `programar-video`: con Zernio programa con tu «sí»; sin conector deja la lista para subir a mano |
| «¿Ya puedo cobrar en TikTok?» | `umbral-de-cobro` |
| «¿Me conviene vender en TikTok Shop?» | `margen-tienda` |
| «Quiero usarlo sin el plugin» | `exportar` |

## Actualizaciones

Solo las que se publican en este repositorio, después de revisarlas.

## Licencia

[MIT](LICENSE). Avisos en [NOTICE](NOTICE). No está afiliado a TikTok ni a ByteDance.
