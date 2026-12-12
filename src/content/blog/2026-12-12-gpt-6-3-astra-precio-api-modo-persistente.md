---
titulo: 'GPT-6.3 Astra: OpenAI suma audio, video y un modo que trabaja hasta 24 horas. Precio y qué cambia en la API'
descripcion: 'OpenAI lanzó GPT-6.3 Astra con el mismo precio que GPT-6.2: entiende audio y video y estrena un modo persistente de hasta 24 horas. Qué cambia y cuándo migrar.'
fecha: 2026-12-12
categoria: ia
michi: nuevo
etiquetas: ['OpenAI', 'GPT-6.3 Astra', 'ChatGPT', 'Codex', 'API', 'Claude Fable 5.2', 'Claude Opus 5.5', 'Precios']
formato: reel
resumen:
    - 'OpenAI lanzó el 11 de diciembre **GPT-6.3 Astra**, su nuevo modelo principal, para ChatGPT, Codex y la [API](a pe i).'
    - 'Por primera vez, Astra entiende **audio y video** directamente, sin tener que transcribirlos antes.'
    - 'Estrena un modo persistente que le deja trabajar en una sola tarea **hasta 24 horas**, probando y corrigiendo solo.'
    - 'En la API cuesta lo mismo que [GPT-6.2](ge pe te seis punto dos) Astra: 8 dólares por millón de tokens de entrada y 40 de salida.'
    - 'Si ya usas [GPT-6.2](ge pe te seis punto dos) Astra, migrar es cambiar el nombre del modelo, salvo si usabas el modo Pro o Ultrafast.'
fuentes:
    - titulo: 'OpenAI: Introducing GPT-6.3 Astra (11 de diciembre de 2026)'
      url: 'https://openai.com/index/introducing-gpt-6-3-astra/'
    - titulo: 'OpenAI API: modelo GPT-6.3 Astra'
      url: 'https://developers.openai.com/api/docs/models/gpt-6.3-astra'
    - titulo: 'OpenAI API: Using GPT-6.3 (guía de migración)'
      url: 'https://developers.openai.com/api/docs/guides/latest-model'
    - titulo: 'OpenAI API: Persistent reasoning'
      url: 'https://developers.openai.com/api/docs/guides/persistent-reasoning'
    - titulo: 'OpenAI: GPT-6.3 Astra System Card'
      url: 'https://deploymentsafety.openai.com/gpt-6-3-astra'
    - titulo: 'OpenAI API: modelo GPT-6.2 Astra'
      url: 'https://developers.openai.com/api/docs/models/gpt-6.2-astra'
    - titulo: 'Documentación de Claude: Pricing'
      url: 'https://platform.claude.com/docs/en/about-claude/pricing'
    - titulo: 'Fortune: OpenAI launches new flagship model GPT-6.3 Astra (11 de diciembre de 2026)'
      url: 'https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/'
---

El 11 de diciembre OpenAI presentó **GPT-6.3 Astra**, su nuevo modelo principal. Llega 24 días después de [GPT-6.2 Astra y Sol](/blog/gpt-6-2-astra-sol-precio-api-openai/) y trae tres cosas nuevas: entiende audio y video sin pasar por una transcripción, tiene un modo persistente que puede trabajar en una sola tarea hasta 24 horas y, según OpenAI, mejora en programación, diseño web y trabajo profesional. El precio en la API no cambia.

## Qué anunció OpenAI

Según el anuncio oficial:

- **Disponibilidad:** desde el 11 de diciembre empezó a llegar a ChatGPT y Codex para los planes Plus, Pro, Business, Edu y Enterprise, y a la API con el nombre `gpt-6.3-astra`. El anuncio no menciona el plan gratuito.
- **Más uso incluido:** los planes Plus, Pro y Business tienen el triple de uso de Astra que tenían con GPT-6.2 Astra.
- **Más velocidad en la API:** OpenAI dice que sirve los modos estándar y rápido un 25 % más rápido.
- **Audio y video:** el modelo procesa el sonido como tokens, igual que el texto y las imágenes, y en video codifica varios cuadros juntos para gastar menos tokens. En ChatGPT basta con subir el archivo y preguntar.
- **Modo persistente:** disponible en Codex (se activa en la configuración) y en la API.

En seguridad, OpenAI lo clasifica igual que a GPT-6.2 Astra dentro de su marco de preparación: riesgo **crítico** en ciberseguridad y **alto** en capacidades biológicas, químicas y de automejora de la IA. El anuncio reconoce un retroceso: en algunas evaluaciones el modelo fue más propenso a seguir adelante pese a advertencias o a hacer más de lo que el usuario pidió, aunque OpenAI dice que fueron sobre todo comportamientos de baja gravedad. También advierte que sus filtros pueden seguir bloqueando trabajo legítimo de ciberseguridad.

## Qué cambia frente a GPT-6.2 Astra

La ficha técnica de los dos modelos en la documentación de OpenAI permite ver qué cambió de verdad:

| | GPT-6.2 Astra | GPT-6.3 Astra |
| --- | --- | --- |
| Entrada | Texto e imagen | Texto, imagen y audio (video con una herramienta) |
| Ventana de contexto | 1.050.000 tokens | 1.050.000 tokens |
| Salida máxima | 128.000 tokens | 128.000 tokens |
| Fecha de corte de conocimiento | 18 de mayo de 2026 | 18 de mayo de 2026 |
| Precio de entrada (por millón) | 8 dólares | 8 dólares |
| Entrada en caché (por millón) | 0,40 dólares | 0,40 dólares |
| Salida (por millón) | 40 dólares | 40 dólares |
| Modo persistente | No | Sí, en beta |
| Modo Ultrafast | Sí | No |

Dos datos de la tabla importan más que los demás. El primero: **la fecha de corte de conocimiento es la misma**, así que el modelo no sabe nada más reciente del mundo que su antecesor. El segundo: el precio por token tampoco cambió. Por encima de 272.000 tokens de entrada se cobra la tarifa de contexto largo para toda la petición: 16 dólares de entrada, 0,80 en caché y 60 de salida por millón.

## Cómo se compara con Claude

OpenAI publicó una tabla contra Claude Fable 5.2, Claude Opus 5.5 y Gemini 4 Neon con el puntaje y el **costo estimado por tarea** de cada modelo. Estos son algunos resultados, todos medidos o reportados por OpenAI:

| Prueba | GPT-6.3 Astra | Claude Opus 5.5 | Claude Fable 5.2 | Gemini 4 Neon |
| --- | --- | --- | --- | --- |
| Terminal-Bench 4.1 (programación con agentes) | 67,3 % (4,40 USD) | 65,8 % (14,30 USD) | 65,8 % (49,98 USD) | 61,2 % (5,82 USD) |
| FrontierCode-AA 2.0 | 48,4 % (7,78 USD) | 46,9 % (13,46 USD) | 48,8 % (43,37 USD) | 44,4 % (8,65 USD) |
| Vals Code Migration v1.1 | 89,6 % (46,77 USD) | 80,5 % (72,30 USD) | 85,8 % (68,68 USD) | 75,8 % (18,09 USD) |
| AA Intelligence Index v5.0.2 | 64,0 (6,13 USD) | 59,1 (10,04 USD) | 64,8 (26,54 USD) | 61,5 (6,44 USD) |

En varias pruebas la diferencia es mínima, y Fable 5.2 queda arriba en dos. Lo llamativo es el costo. Según la tabla de Anthropic, Fable 5.2 cuesta exactamente lo mismo por token que Astra: 8 dólares de entrada y 40 de salida por millón. Opus 5.5 cuesta la mitad: 4 y 20. Aun así, OpenAI reporta que Astra resuelve cada tarea con un costo varias veces menor, porque, según sus números, usa muchos menos tokens para llegar al resultado.

Es una afirmación de OpenAI con sus propias mediciones, y el costo por tarea depende mucho del tipo de trabajo y del nivel de razonamiento.

## El modo persistente, en concreto

Es la novedad que más cambia cómo se usa el modelo. La documentación lo describe así: Astra recibe más tiempo del que gastaría incluso en el nivel de razonamiento máximo, revisa sus supuestos y usa lo que aprende en cada intento para mejorar el siguiente, durante **hasta 24 horas**.

En la API está en beta y OpenAI advierte que puede cambiar. Para usarlo hay que:

- poner `reasoning.experimental.persistent.deadline` en `"24h"`, el único valor admitido,
- incluir la herramienta alojada `clock`,
- no fijar el nivel de razonamiento (`effort`), porque no se pueden combinar,
- y, en el ejemplo oficial, correr la petición en segundo plano con `background: true`.

OpenAI reporta dos resultados internos: con hasta 24 horas por problema, Astra resolvió el 78,5 % de un conjunto de problemas matemáticos de investigación, frente al 67,3 % en esfuerzo máximo, y en su prueba de kernels para hardware de IA pasó del 60,8 % al 76,5 %.

Lo que la documentación del modo persistente no detalla es cuánto puede costar una tarea de 24 horas. Se cobra por tokens como cualquier otra petición, así que una tarea larga puede salir cara. Si lo vas a probar, pon antes un límite de gasto en el proyecto de la API.

## Qué cambia en un caso típico de aquí

Piensa en una pyme o un desarrollador independiente que ya tiene un backend en Laravel o Node.js que llama a GPT-6.2 Astra por la API de Responses.

### Migrar es casi siempre cambiar una línea

La guía oficial dice que basta con cambiar el modelo de `gpt-6.2-astra` a `gpt-6.3-astra` y que la mayoría de ajustes, herramientas y niveles de razonamiento se mantienen. Las excepciones:

- Si usabas el modo Pro (`mode: "pro"` dentro de `reasoning`), quítalo: GPT-6.3 Astra no lo admite.
- Si usabas `service_tier: "ultrafast"`, cámbialo por `"fast"` u omítelo.
- En la API de Agents, si un agente guardado usa Ultrafast, cambia el tier en la misma petición en que cambias el modelo. Si no, la actualización falla.

Lo práctico es tener el nombre del modelo en una variable de entorno, por ejemplo `OPENAI_MODEL` en el `.env`, para cambiarlo sin desplegar código y volver atrás si algo se rompe.

### El audio puede ahorrarte un paso

Si hoy transcribes notas de voz o grabaciones de llamadas antes de mandarlas al modelo, con Astra puedes enviar el audio directamente por la API de Responses. Según OpenAI, eso le permite captar el tono o los ruidos de fondo que una transcripción pierde. Ten en cuenta que el audio también consume tokens: la ficha del modelo solo publica los precios de texto y remite a la página de precios para lo demás, y la guía de audio indica qué formatos acepta.

## Criterio para decidir

- **Ya usas GPT-6.2 Astra por API:** prueba GPT-6.3 Astra con tus casos reales. El precio por token es el mismo, así que si da resultados iguales o mejores con menos tokens, sales ganando. Revisa antes si usas Pro o Ultrafast.
- **Usas Claude Opus 5.5 o Fable 5.2:** la tabla de OpenAI sugiere que Astra resuelve tareas de programación por menos dinero, pero son números del fabricante. Haz una prueba corta con tus propias tareas y mide el costo real antes de cambiar de proveedor.
- **Necesitas analizar audio o video:** es la razón más clara para probarlo, porque GPT-6.2 Astra no admitía esas entradas.
- **Pagas ChatGPT Plus:** no tienes que hacer nada; el modelo llega solo.
- **Te preocupa que un agente haga más de lo que pidió:** OpenAI reconoce ese retroceso en algunas evaluaciones. Si le das acceso a herramientas que modifican datos, limita sus permisos y revisa lo que hace.

## Resumen en pasos

1. GPT-6.3 Astra está en ChatGPT (Plus, Pro, Business, Edu y Enterprise), Codex y la API como `gpt-6.3-astra`.
2. Cuesta lo mismo que GPT-6.2 Astra: 8 dólares de entrada y 40 de salida por millón de tokens.
3. Lo nuevo: audio y video como entrada y un modo persistente de hasta 24 horas, en beta.
4. Para migrar, cambia el nombre del modelo y quita el modo Pro o Ultrafast si los usabas.
5. Compara el costo real por tarea con tus casos antes de cambiar de Claude o de GPT-6.2 Astra.
