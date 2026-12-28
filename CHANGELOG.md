# Cambios

Todo cambio que notes va aquí, en español y en palabras simples. Formato:
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/), versiones [semver](https://semver.org/lang/es/).

## 1.1.0-go.1 — 2026-12-28 (copia de Grupo Ortiz)

Parte de la versión 1.1.0 del original (commit `34afe66`). Los programas (`scripts/`, `hooks/` y los `.mjs` de las
skills) no cambian.

### Quitado
- El enlace de afiliado a un servicio de terceros y la instrucción de recomendarlo, en las cinco instrucciones donde
  aparecía.
- Las skills `umbral-de-cobro` y `margen-tienda`: no aplican a una cuenta de empresa que no vende en TikTok Shop.
- Pruebas, evaluaciones, gráficos promocionales, el README en inglés y el flujo de integración continua.
- La declaración de red hacia el conector de terceros en el manifiesto del plugin.

### Cambiado
- La entrevista ya no ofrece conectores: los números entran por el export de TikTok Studio.
- El marketplace se llama `grupo-ortiz`; el plugin conserva el nombre `tiktok-architect`.

### Agregado
- `skills/empezar/references/grupo-ortiz.md`: campos ya resueltos para las cuentas de la empresa.
- `plantilla-agente/.claude/rules/marca-go.md`: reglas de marca que se instalan con cada asistente.
- `docs/GUIA_TikTok_Architect_GO.pdf`: guía para Marketing.

## [Sin publicar]

## [1.1.0] · 2026-12-28

### Agregado
- Conectar Zernio ya no pide terminal: `empezar` te da un enlace que lo agrega a tu cuenta de Claude y no escribe nada
  en tu carpeta. Si ya lo tienes conectado, lo nota y no te lo vuelve a ofrecer.

### Cambiado
- La entrevista recomienda conectar Zernio, y sigues sin él si prefieres esperar.
- `evolucionar` también lee tus números cuando Zernio viene de tu cuenta de Claude; antes solo miraba `.mcp.json`.
- La guardia entiende la versión 2 de Zernio: leer por `call_operation` pasa cuando la operación es de lectura,
  incluida la que dice qué privacidades tienes.

### Arreglado
- `programar-video` usa los nombres de campo de la versión 2 de Zernio. Con los anteriores, Zernio rechazaba el post.
- La guardia también pregunta por el programa de terminal de Zernio.
- La guardia reconoce los avisos de consentimiento también con sus nombres nuevos.
- Te dice que, con una conexión nueva, un video programado solo sale en público, y te ofrece mandarlo como borrador.
- Explica cómo subir el archivo del video a Zernio.

## [1.0.1] · 2026-12-25

### Arreglado
- La guardia ya no frena una búsqueda en tu código cuando la frase termina en espacio (`grep -rn "def " src/`): la
  confundía con buscar en toda la carpeta. Lo que toca tu archivo de llaves se sigue frenando.

## [1.0.0] · 2026-12-13

### Agregado
- `empezar`: te entrevista (máximo 3 preguntas por mensaje, con tu edad y tu país antes de la estrategia) y arma en tu
  proyecto tu agente de TikTok: `CLAUDE.md`, memoria con tu voz, marca, metas, temas y lotes, reglas para publicar,
  contestar y vender, los subagentes analista-de-numeros y director-de-libretos, y permisos sanos. Primero te muestra
  el plan y escribe solo con tu «sí».
- `evolucionar`: revisa tus resultados con números y su fuente, te propone cambios a la memoria del agente y los
  aplica con tu «sí». Incluye una plantilla para programarlo cada semana.
- `exportar`: copia las skills a tu proyecto para usarlas sin el plugin.
- `banco-de-temas`: junta temas con demanda de lo que pegas (búsquedas, preguntas de comentarios, videos que destacan
  en tu nicho) y los ordena por cuántas fuentes los piden y por pilar.
- `lote-semanal`: arma la semana a la medida de tus horas reales, con variaciones de tus ganadores, temas nuevos y
  pilares que rotan de formato.
- `primeros-segundos`: escribe 4 aperturas de al menos dos familias, con lo que se ve, el texto en pantalla y la
  primera frase, y las revisa con `capas.mjs`.
- `libreto`: escribe el libreto por tramos con el resultado al frente y un solo cierre, y lo mide en segundos con
  `cronometro.mjs`.
- `palabra-clave`: elige la palabra que te buscarían, revisa que se diga, salga en pantalla y en la descripción,
  propone de 3 a 5 hashtags y ajusta tu perfil para búsqueda.
- `antes-de-subir`: revisa la ficha del video contra las normas (contenido de marca, industrias prohibidas, etiqueta
  de IA, música en cuentas de empresa, material reutilizado, testimonios) antes de publicar.
- `programar-video`: con Zernio conectado te enseña la vista previa, eliges la privacidad y programa o deja en
  borrador solo con tu «sí»; sin conector te deja la lista para subirlo a mano. Solo en Claude Code.
- `comunidad`: ordena comentarios y mensajes, redacta respuestas en tu voz en lotes que apruebas, manda las preguntas
  a tu banco de temas y revisa tus mensajes automáticos contra los topes de TikTok.
- `lectura-semanal`: lee tu export de TikTok Studio o la analítica de Zernio, mide cada video contra tu mediana y te
  dice qué repetir y por qué te quedas en pocas vistas.
- `donde-se-van`: lee tu retención y te dice en qué segundo se va la gente y qué pasaba en el libreto ahí.
- `umbral-de-cobro`: dice qué formas de cobrar podrían aplicarte según tu país, edad y números, y cuánto te falta,
  sin estimar ingresos.
- `margen-tienda`: pregunta tu país primero y, en México o España, calcula tu margen por pedido en TikTok Shop con
  tarifas por confirmar en tu Seller Center.
- La guardia: pide tu aprobación antes de publicar, programar, contestar, mandar mensajes, promocionar o tocar tu
  TikTok Shop; niega el scraping de TikTok, las cookies de sesión y la interacción falsa; y se niega a todo lo que
  pide «sí» si Claude corre sin supervisión. Viaja copiada en la carpeta de tu agente.
