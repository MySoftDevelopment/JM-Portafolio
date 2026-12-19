---
titulo: 'Gemini Helium reemplaza a Hydrogen: mismo precio, menos tokens y qué revisar antes de migrar'
descripcion: 'Google lanzó Gemini Helium, sucesor de Hydrogen, a 1,50 y 7,50 dólares por millón de tokens. Qué mejora según Google, qué cambia en la API y cuándo migrar.'
fecha: 2026-12-19
categoria: ia
michi: nuevo
etiquetas: ['Google', 'Gemini', 'Gemini Helium', 'Gemini Hydrogen', 'Gemini API', 'Agentes de IA', 'Precios']
formato: carrusel
resumen:
    - 'Google lanzó **Gemini Helium**, el sucesor de Gemini Hydrogen, para código, agentes y tareas de alto volumen.'
    - 'Cuesta lo mismo que Hydrogen: 1,50 dólares por millón de tokens de entrada y 7,50 de salida, con plan gratuito en la API.'
    - 'Según Google, iguala el mejor resultado de Hydrogen con más de un 40 % menos de tokens de salida. Al mismo precio, eso es ahorro.'
    - 'Migrar desde Hydrogen es casi solo cambiar el modelo, pero cambia cómo procesa los **PDF** y los videos por defecto.'
    - 'Prueba Helium con tus propios prompts y mide tokens y calidad antes de cambiar en producción.'
fuentes:
    - titulo: 'Google: Introducing Gemini Helium (18 de diciembre de 2026)'
      url: 'https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/'
    - titulo: 'Gemini API: What''s new in Gemini Helium (guía de migración)'
      url: 'https://ai.google.dev/gemini-api/docs/whats-new-gemini-helium'
    - titulo: 'Gemini API: ficha del modelo gemini-helium'
      url: 'https://ai.google.dev/gemini-api/docs/models/gemini-helium'
    - titulo: 'Gemini API: registro de cambios (18 de diciembre de 2026)'
      url: 'https://ai.google.dev/gemini-api/docs/changelog'
    - titulo: 'Gemini API: precios'
      url: 'https://ai.google.dev/gemini-api/docs/pricing'
    - titulo: 'Gemini API: modelos obsoletos y fechas de retiro'
      url: 'https://ai.google.dev/gemini-api/docs/deprecations'
---

Hace cinco semanas contamos el lanzamiento de [Gemini 4 Hydrogen](/blog/gemini-4-hydrogen-precio-api-migrar-flash/), el modelo rápido y barato de Google. El 18 de diciembre Google presentó su sucesor: **Gemini Helium**. Según el registro de cambios de la Gemini API, Helium sale como versión estable (GA) en el plan gratuito y en el de pago, y "sucede" a `gemini-4-hydrogen`.

Lo importante para quien desarrolla: el precio por token no cambia, pero Google afirma que el modelo necesita menos tokens para el mismo resultado. Y la migración desde Hydrogen es mucho más sencilla que la que vimos desde Gemini 3.8 Flash, aunque trae dos cambios de comportamiento que pueden pasar desapercibidos.

## Qué anunció Google

Según el anuncio firmado por Koray Kavukcuoglu, de Google DeepMind, y la documentación de la API:

- **Identificador del modelo:** `gemini-helium`. A diferencia de Hydrogen (`gemini-4-hydrogen`), el identificador ya no lleva el número de la familia.
- **Entradas y salida:** entra texto, imagen, video, audio y documentos (PDF, Office y OpenDocument); sale texto.
- **Contexto:** 1.048.576 tokens compartidos entre entrada, razonamiento y salida. Cada respuesta tiene por defecto un máximo de 65.536 tokens.
- **Cinco niveles de razonamiento:** vuelve `minimal` (razonamiento casi apagado), junto a `low`, `medium`, `high` (el predeterminado) y `xhigh`. En Hydrogen, `minimal` devolvía error.
- **Precio estándar:** 1,50 dólares por millón de tokens de entrada y 7,50 por millón de salida, con los tokens de razonamiento cobrados como salida. Es exactamente el precio de Hydrogen.
- **Dónde está:** Gemini API, Google AI Studio, Google Antigravity, Gemini para empresas y la app de Gemini. En el modo IA de la Búsqueda llega a suscriptores de Google AI Pro y Ultra. En la app, los usuarios gratuitos lo reciben cuando la selección automática de modelo lo considera adecuado.
- **Agente de Gemini:** Google lo pone como modelo predeterminado del nuevo agente de la app de Gemini.

## Helium frente a Hydrogen, en cifras de Google

Todas las cifras son de Google sobre su propio modelo, comparadas con su modelo anterior. Sirven para orientarse, no reemplazan una prueba con tus datos.

| Prueba | Gemini Helium | Gemini Hydrogen |
| --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1 (`xhigh`) | 55 | 50 |
| Code Arena: WebDev (Arena) | 1.755 | 1.699 |
| SWE-sweep con el arnés mini-SWE (`xhigh`) | 9,1 % | 5,3 % |
| Agents' Last Exam | 74,3 % | 67,3 % |
| HLE-Diamond (`xhigh`) | 64,7 % | 58,8 % |
| GraphWalks, contexto de 256.000 a 1 millón de tokens | 86,8 % | 58,5 % |
| Ataques de inyección indirecta de prompts que funcionaron (Gray Swan 2.0) | 1,3 % | 3,7 % |

Además de la tabla, Google afirma que:

- En su nivel predeterminado, Helium **iguala la mejor puntuación de Hydrogen usando más de un 40 % menos de tokens de salida**.
- En sus pruebas internas de programación en vivo, baja el costo estimado entre 20 % y 30 % en `medium`, y en `xhigh` completa turnos de código hasta dos veces más rápido.
- Los desarrolladores cancelan o revierten sus cambios un 40 % menos, y el modelo hace menos de la mitad de acciones no pedidas que Hydrogen.

Un detalle sobre el índice de Artificial Analysis: en noviembre Google reportó 54 para Hydrogen en `xhigh`, y ahora reporta 50 en la versión 5.1 del índice. No es una contradicción: cambió la versión del índice, así que no conviene comparar cifras de anuncios distintos.

## Lo que el anuncio no pone en primer plano

**El ahorro viene de los tokens, no de la tarifa.** El precio por millón es idéntico al de Hydrogen. Si de verdad gasta menos tokens para la misma tarea, la factura baja; si tu caso no se parece a las pruebas de Google, puede no bajar nada. Hay que medirlo.

**El código seguro sigue siendo la excepción.** En TrustyWebBench v1.8, una evaluación interna que mide si el modelo genera código seguro desde el principio, Helium saca 7,5 % frente a 1,5 % de Hydrogen. Es cinco veces mejor, pero en números absolutos significa que en esa prueba la gran mayoría del código generado no salió seguro de entrada. Revisar el código del modelo sigue siendo obligatorio.

**Hydrogen no tiene fecha de retiro.** En la página de modelos obsoletos de la API, `gemini-4-hydrogen` aparece sin fecha de apagado anunciada. No hay que migrar con afán.

**Tiene modalidades más baratas y una más cara.** Batch y Flex cuestan la mitad (0,75 y 3,75 dólares por millón) para procesos sin prisa. La modalidad Priority cuesta 2,70 y 13,50.

## Qué cambia al migrar

La guía oficial dice que pasar de Hydrogen (o de Carbon, Neon o Argon) a Helium usa el mismo esquema de petición. Lo que hay que revisar:

1. **El identificador del modelo:** cambia a `gemini-helium`.
2. **Los PDF.** Si no especificas opciones de procesamiento, Helium envía solo imágenes de cada página renderizadas a 288 DPI, sin el texto extraído del archivo. El modelo sigue leyendo el texto visualmente. Si tu flujo necesita el texto extraído, hay que pedir `content_layers` con `["page_image", "page_text"]`, y ese texto se cobra aparte.
3. **Los videos.** Con las versiones compatibles del SDK de Google GenAI, si no indicas `processing` en un video, el valor por defecto es `"auto"`: los clips cortos se procesan de forma estática y los largos de forma agéntica. En peticiones en segundo plano (`background` en `true`) el valor por defecto vuelve a `"static"`, así que allí hay que pedir `"auto"` de forma explícita.
4. **El nivel `minimal`.** Es nuevo para quien viene de Hydrogen y sirve para chat rápido, extracción y clasificación.

Si vienes de **Gemini 3.8 Flash**, aplican además los cambios que explicamos con Hydrogen: no hay caché explícito, `temperature`, `top_p` y `top_k` dejan de servir, el contexto es una sola ventana y el razonamiento por defecto es `high`.

## Cómo comprobarlo en tu proyecto

Ubica qué modelo usas y si mandas PDF o video al modelo. En un proyecto Laravel, Node.js o Expo, desde la raíz:

```bash
# Dónde se nombra un modelo de Gemini
grep -rnE "gemini-[0-9a-z.-]+" --include=*.{php,ts,tsx,js,mjs,env} . --exclude-dir={node_modules,vendor}

# Dónde envías PDF o video (los dos cambian de comportamiento por defecto)
grep -rnE "application/pdf|video/mp4|mime_type|mimeType" --include=*.{php,ts,tsx,js,mjs} . --exclude-dir={node_modules,vendor}
```

Si el nombre del modelo está en una variable de entorno, como recomendamos con Hydrogen, la prueba es cambiar `GEMINI_MODEL` en un entorno aparte y comparar respuestas y tokens.

## Criterio para decidir

Esto es análisis a partir de los precios y la documentación oficial.

**Si usas Hydrogen hoy**, el cambio es de bajo riesgo: mismo precio y mismo esquema de petición. Pruébalo con una muestra de tus peticiones reales. Si los tokens de salida bajan y la calidad se mantiene, cambia. Un ejemplo con números redondos: si hoy generas 1 millón de tokens de salida al día con Hydrogen, pagas 7,50 dólares diarios solo en salida; si Helium hiciera la misma tarea con un 40 % menos, serían 4,50. Ese 40 % es la cifra de Google en su nivel predeterminado, no una garantía para tu caso.

**Si procesas PDF**, prueba primero con tus documentos, sobre todo los que tienen tablas o texto pequeño, porque el modelo ya no recibe el texto extraído por defecto. Si notas errores, pide `page_text` y cuenta con que esos tokens se cobran.

**Si sigues en Gemini 3.8 Flash**, el 1 de enero de 2027 su precio sube a 1,50 y 7,50 dólares, el mismo de Helium. Desde esa fecha no hay ahorro por quedarse en Flash, y la guía de Helium incluye una ruta de migración desde 3.8 Flash. La migración desde Flash sí rompe código, así que conviene empezar las pruebas esta semana, no el 2 de enero. Si cobras en pesos y pagas la API en dólares, ese salto de precio se nota.

**Si tu carga es clasificación o enrutamiento simple**, Google mismo recomienda mantener Gemini 3.5 Flash-Lite, que cuesta 0,30 dólares por millón de entrada y 2,50 de salida.

Si comparas proveedores, compara con tus propios prompts: los benchmarks de cada empresa siempre favorecen a su modelo.

## Resumen en pasos

1. **Qué pasó:** el 18 de diciembre Google lanzó Gemini Helium (`gemini-helium`), sucesor de Hydrogen, estable y con plan gratuito en la API.
2. **Cuánto cuesta:** 1,50 dólares por millón de tokens de entrada y 7,50 de salida, igual que Hydrogen; Batch y Flex, a mitad de precio.
3. **Qué mejora, según Google:** mejores resultados en código, agentes y contexto largo, y más de un 40 % menos de tokens de salida para igualar a Hydrogen.
4. **Qué revisar al migrar:** el identificador del modelo, el procesamiento de PDF (solo imágenes por defecto) y el de video (`"auto"` por defecto).
5. **Qué hacer hoy:** busca en tu código el modelo y los envíos de PDF o video, prueba Helium en un entorno aparte midiendo tokens y calidad, y si sigues en 3.8 Flash, planea la migración antes del 1 de enero.
