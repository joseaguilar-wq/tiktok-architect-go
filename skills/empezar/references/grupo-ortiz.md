# Grupo Ortiz: lo que esta copia ya trae resuelto

Esta copia del plugin es para las cuentas de TikTok de Grupo Ortiz y sus marcas. Lo de aquí no se pregunta en la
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
| `VENTA` | `externa` | No se vende por TikTok Shop: el cliente escribe o entra al sitio |
| `CONTENIDO_DE_MARCA` | `no` | Cámbialo a «sí» solo si hay una colaboración pagada o producto regalado |
| `CONECTORES` | `Ninguno: exportas de TikTok Studio cada lunes` | Ver [conectores.md](conectores.md#en-grupo-ortiz-conectores-apagados) |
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
- Qué número dice que va bien. Si la cuenta busca clientes, recomienda «mensajes de interesados por semana».

## Recomendaciones que cambian en una cuenta de empresa

- No recomiendes «cuenta de creador»: la cuenta ya es de empresa. Dilo así: «en cuenta de empresa la música sale de la
  biblioteca comercial; los sonidos en tendencia no se pueden usar».
- Cobrar como creador, LIVE con regalos y TikTok Shop no aplican: no los ofrezcas.
- `SALE_A_CUADRO`: pregunta quién sale. Una persona de planta o de oficina solo sale con su autorización.

## Reglas de marca

Se instalan en el proyecto como `.claude/rules/marca-go.md` y mandan sobre cualquier borrador. Son el punto de
partida. Un cambio se hace en este repositorio para que llegue a todas las cuentas: el instalador vuelve a escribir
`.claude/rules/` cada vez que pone al día un agente.
