# Grupo Ortiz: lo que ya viene resuelto

Este plugin es para las cuentas de TikTok de Grupo Ortiz y sus marcas. Lo de aquí no se pregunta en la
entrevista: se usa y se dice en «Supuse esto». Si la persona corrige un valor, manda lo que ella diga, salvo las
reglas de marca.

## Campos que ya tienen valor

| Campo | Valor | Por qué |
|---|---|---|
| `PAIS` | `MX` | La empresa opera en México |
| `ZONA_HORARIA` | `America/Mexico_City` | Hora del centro de México |
| `EDAD_RANGO` | `18+` | La cuenta es de una empresa |
| `TIPO_CUENTA_TT` | `empresa` | Cuenta de empresa: la música sale solo de la biblioteca comercial |
| `IDIOMA` | `español` | |
| `VENTA` | `externa` | El cliente escribe o entra al sitio. Cámbialo a `shop` si la marca ya tiene tienda en TikTok Shop México |
| `CONTENIDO_DE_MARCA` | `no` | Se refiere a otras marcas. Cámbialo a «sí» solo si hay una colaboración pagada o producto regalado. Lo propio va aparte: ver «El aviso de contenido comercial» |
| `FUENTE_METRICAS` | `export de TikTok Studio (Analytics → Export Data)` | |

A `NO_HACER` agrégale siempre, además de lo que diga la persona: «Publicar cifras internas de la empresa», «Nombrar a
competidores» y «Prometer resultados garantizados».

## Lo que sí se pregunta

- Quién lleva la cuenta (`NOMBRE`) y de qué marca o división es (`NEGOCIO`). Grupo Ortiz tiene varias divisiones de
  producto y marcas propias: no supongas cuál.
- El producto o la línea que quiere mover (`OFERTA`) y a qué comprador le habla (`PUBLICO`). Industria, campo,
  distribuidor o negocio chico cambian el tema y el tono.
- La voz. Pide 2 o 3 textos ya publicados por la marca que le gusten (`VOZ_EJEMPLOS`). No hay una voz de fábrica: sale
  de esos ejemplos.
- Usuario, tema central, pilares, videos y horas por semana, día de grabación y si alguien sale a cuadro.
- Si empieza sin conectar nada o conecta Zernio (`CONECTORES`): [conectores.md](conectores.md#en-grupo-ortiz-zernio-es-opcional).
- Qué número dice que va bien. Si la cuenta busca clientes, recomienda «mensajes de interesados por semana».

## Recomendaciones que cambian en una cuenta de empresa

- No recomiendes «cuenta de creador»: la cuenta ya es de empresa. Dilo así: «en cuenta de empresa la música sale de la
  biblioteca comercial; los sonidos en tendencia no se pueden usar».
- Cobrar como creador no es la meta de una cuenta de empresa: en México, Creator Rewards pide cuenta personal. No lo
  ofrezcas; si preguntan, corre `umbral-de-cobro` con `--tipo empresa` y dilo así.
- TikTok Shop: no lo ofrezcas de entrada. Si preguntan, `margen-tienda` hace la cuenta. Costos y márgenes son cifras
  internas: se quedan en `trabajo/` y nunca pasan a un video, una descripción ni una respuesta.
- `SALE_A_CUADRO`: pregunta quién sale. Una persona de planta o de oficina solo sale con su autorización.

## El aviso de contenido comercial
Casi todo lo que publica una cuenta de empresa promueve a la propia empresa, y TikTok pide el aviso también en ese caso,
aunque nadie haya pagado: se enciende y se elige «Tu marca». El video sale con la etiqueta «Contenido promocional» y,
según TikTok, eso no cambia su distribución. Sin el aviso, TikTok puede quitar o restringir la publicación. En la ficha
de `antes-de-subir` es `promueve_lo_propio`.

## Reglas de marca

Se instalan en el proyecto como `.claude/rules/marca-go.md` y mandan sobre cualquier borrador. Son el punto de
partida. Un cambio se hace en este repositorio para que llegue a todas las cuentas: el instalador vuelve a escribir
`.claude/rules/` cada vez que pone al día un agente.
