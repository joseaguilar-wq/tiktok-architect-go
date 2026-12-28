# TikTok Architect en Grupo Ortiz

Plugin de Claude que entrevista a quien lleva una cuenta de TikTok y le arma un asistente en su carpeta: temas, plan
de la semana, ganchos, libretos medidos en segundos, descripción con palabra clave, revisión antes de subir y lectura
de números. Nada se publica, se contesta ni se paga sin un «sí».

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
| Sin enlaces de referido | El asistente no recomienda servicios de pago ni usa enlaces de afiliado |
| Conectores apagados | La entrevista no ofrece conectar servicios externos. Los números entran por el export de TikTok Studio |
| Reglas de marca | Cada asistente se instala con `.claude/rules/marca-go.md` |
| Respuestas ya puestas | País, edad, tipo de cuenta, venta y conectores no se preguntan: `skills/empezar/references/grupo-ortiz.md` |
| Solo lo que aplica | Sin skills de cobro como creador ni de margen de TikTok Shop |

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
| `/tiktok-architect:programar-video` | `programar-video`: sin conector deja la lista para subir a mano |
| «Quiero usarlo sin el plugin» | `exportar` |

## Actualizaciones

Solo las que se publican en este repositorio, después de revisarlas.

## Licencia

[MIT](LICENSE). Avisos en [NOTICE](NOTICE). No está afiliado a TikTok ni a ByteDance.
