# TikTok Architect, copia de Grupo Ortiz

Plugin de Claude que entrevista a quien lleva una cuenta de TikTok y le arma un asistente en su carpeta: temas, plan
de la semana, ganchos, libretos medidos en segundos, descripción con palabra clave, revisión antes de subir y lectura
de números. Nada se publica, se contesta ni se paga sin un «sí».

Esta es la copia que usa el equipo de Marketing de Grupo Ortiz. Parte de la versión 1.1.0 de
[TikTok Architect](https://github.com/soyenriquerocha/tiktok-architect), obra original de Enrique Rocha
(@soyenriquerocha), con licencia MIT.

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

## Qué cambia frente al original

| Cambio | Detalle |
|---|---|
| Sin enlaces de referido | El original le pedía al asistente recomendar un servicio de pago con el enlace de afiliado del autor. Se quitó de las cinco instrucciones donde aparecía |
| Conectores apagados | La entrevista ya no ofrece conectar servicios externos. Los números entran por el export de TikTok Studio |
| Reglas de marca | Cada asistente se instala con `.claude/rules/marca-go.md` |
| Respuestas ya puestas | País, edad, tipo de cuenta, venta y conectores no se preguntan: `skills/empezar/references/grupo-ortiz.md` |
| Fuera lo que no aplica | Las skills de cobro como creador y de margen de TikTok Shop |
| Fuera lo que no se distribuye | Pruebas, evaluaciones, gráficos promocionales y el flujo de integración continua del original |

Los programas del plugin (`scripts/`, `hooks/` y los `.mjs` de cada skill) son los del original, sin cambios.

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

Solo las que se publican en este repositorio, después de revisarlas contra el original.

## Licencia y crédito

[MIT](LICENSE). El aviso de autoría está en [NOTICE](NOTICE). No está afiliado a TikTok ni a ByteDance.
