---
titulo: 'Claude Opus 5.6 y Sonnet 5.6: mismo precio, más capacidad y cambios en la API que rompen código'
descripcion: 'Anthropic lanzó Claude Opus 5.6 y Sonnet 5.6 al precio de la versión 5.5. Qué mejora, qué bloquea y qué revisar en tu código antes de cambiar el modelo.'
fecha: 2026-12-23
categoria: ia
michi: chat
etiquetas: ['Anthropic', 'Claude', 'Claude Opus 5.6', 'Claude Sonnet 5.6', 'API de Claude', 'Claude Fable 5.2', 'Migración']
formato: reel
resumen:
    - 'Anthropic lanzó **Claude Opus 5.6** y Sonnet 5.6, más capaces que la versión 5.5 y al mismo precio por token.'
    - 'Sonnet 5.6 pasa a ser el modelo por defecto del plan gratuito de Claude. Opus 5.6 está en todos los planes pagos.'
    - 'En las pruebas de Anthropic, Opus 5.6 supera a Fable 5.2 en todo lo publicado y cuesta **la mitad** por token.'
    - 'Llegan con bloqueos en biología, criptografía y preentrenamiento de modelos: esas preguntas pasan a un modelo anterior.'
    - 'Si usas la [API](a pe i), ojo: el razonamiento ya no se puede apagar y pedirlo apagado devuelve un **error 400**. Revisa tu código antes de cambiar el modelo.'
fuentes:
    - titulo: 'Anthropic: Introducing Claude Opus 5.6 and Claude Sonnet 5.6 (21 de diciembre de 2026)'
      url: 'https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6'
    - titulo: 'Claude Platform Docs: Claude Opus 5.6 migration guide'
      url: 'https://platform.claude.com/docs/en/models/opus-5-6/migration-guide'
    - titulo: 'Claude Platform Docs: Claude Sonnet 5.6 migration guide'
      url: 'https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide'
    - titulo: 'Claude Platform Docs: Fallback models'
      url: 'https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models'
---

El 21 de diciembre Anthropic lanzó **Claude Opus 5.6** y **Claude Sonnet 5.6**, la actualización de sus dos modelos principales. Salieron el mismo día que OpenAI presentó [GPT-Ada](/blog/gpt-ada-openai-voyager-acceso-capacidades/), pero con una diferencia de fondo: GPT-Ada es solo para empresas invitadas, y los modelos de Anthropic están disponibles desde ya para cualquiera, en las apps y en la API, al mismo precio que sus antecesores.

Para quien usa Claude en el chat, son modelos mejores sin pagar más. Para quien lo tiene integrado en una aplicación, cambiar el nombre del modelo no basta: hay cambios en la API que devuelven errores.

## Qué anunció Anthropic

Según el anuncio oficial:

- **Opus 5.6** es, según la empresa, una mejora sustancial frente a Opus 5.5. Revisa más su propio trabajo y mejora sobre todo en visión y razonamiento espacial: simulaciones, front-end, lectura de gráficas y documentos densos y modelos 3D.
- **Sonnet 5.6** también mejora mucho frente a Sonnet 5.5, es más confiable en trabajo repetitivo de alto volumen y es el nuevo modelo por defecto del **plan gratuito** de claude.ai.
- Ambos están en todos los planes pagos y en la API, además de Amazon Web Services, Google Cloud y Microsoft Foundry. Los identificadores son `claude-opus-5-6` y `claude-sonnet-5-6`.
- Del 21 de diciembre al 3 de enero, Anthropic sube **hasta el doble** los límites de uso en los planes Pro, Max, Ultra, Team y Enterprise por puesto que cumplan las condiciones.

### Precios

En la API, el precio por token no cambia, en dólares por millón de tokens:

| Modelo | Entrada | Salida |
| --- | --- | --- |
| Opus 5.6 | 4 | 20 |
| Sonnet 5.6 | 2 | 10 |
| Opus 5.6, modo rápido (por ahora en Google Cloud) | 8 | 40 |

El modo rápido va hasta 2,5 veces más rápido y llegará pronto a la plataforma propia de Claude.

## Qué mejora, con datos

Estas cifras son de Anthropic, a máximo esfuerzo salvo que se indique otra cosa. No hay todavía una evaluación independiente completa.

| Prueba | Opus 5.6 | Opus 5.5 | Sonnet 5.6 | Sonnet 5.5 | GPT-6.3 Astra |
| --- | --- | --- | --- | --- | --- |
| FrontierCode 2.0 (programación con agentes) | 57,6 % | 47,3 % | 52,1 % | 42,2 % | 44,1 % |
| Terminal-Bench 4.1 | 73,0 % | 69,2 % | 67,9 % | 68,8 % | 67,3 % |
| Índice de inteligencia de Artificial Analysis v5.1 | 65 | 55 | 59 | 52 | 61 |
| AutomationBench 1.5 (flujos de negocio) | 63,0 % | 27,0 % | 50,0 % | 35,0 % | 45,0 % |

Dos matices que el titular no cuenta. Primero, en Terminal-Bench 4.1 Sonnet 5.6 queda levemente por debajo de Sonnet 5.5. Segundo, en AutomationBench el mejor puntaje de la tabla no es de Anthropic: Gemini 4 Neon marca 71,0 %.

Sobre el costo por tarea, Anthropic dice que Opus 5.6 rinde más que Opus 5.5 con un costo igual o menor. Sonnet 5.6, en cambio, cuesta más por intento que Sonnet 5.5 a esfuerzo medio en FrontierCode (0,59 contra 0,37 dólares), aunque rinde mucho más.

## Lo que bloquean

Los dos modelos traen clasificadores que, ante ciertos pedidos, en la mayoría de los casos pasan la conversación a un modelo anterior y le avisan al usuario. En las apps es automático; en la API hay que activarlo.

- **Biología:** Anthropic concluyó que Opus 5.6, sin protecciones, alcanza su umbral CB-2 de riesgo químico y biológico, y retrasó su salida hasta reforzar esas protecciones. Lo bloqueado en Opus 5.6 pasa a Opus 5; en Sonnet 5.6, a Sonnet 5.5.
- **Criptografía y matemáticas avanzadas:** la mayoría de la investigación en criptografía, teoría de números, complejidad y algoritmos cuánticos pasa a Opus 5.5 o Sonnet 5.5. Va en la línea del cambio de política de uso que ya [habíamos contado](/blog/anthropic-prohibe-claude-romper-criptografia-curvas-elipticas/).
- **Preentrenamiento de LLM:** solo en Opus 5.6. Datos, tokenizadores, arquitecturas, optimizadores y escalamiento pasan a Opus 5.5, como [se había anunciado](/blog/anthropic-bloquea-claude-investigacion-preentrenamiento-llm/). Anthropic estima que afecta a menos del 0,1 % de las sesiones.
- **Ciberseguridad:** se mantienen los mismos clasificadores de la versión 5.5 contra, por ejemplo, escribir exploits.

La empresa admite que los bloqueos son conservadores y que habrá falsos positivos.

## Comparación que el anuncio no hace: Opus 5.6 frente a Fable 5.2

Esta sección es análisis a partir de las cifras publicadas.

En noviembre contamos que [Claude Fable 5.2](/blog/claude-fable-5-2-mythos-precio-novedades/) cuesta 8 dólares por millón de tokens de entrada y 40 de salida, el doble que Opus. En la tabla del anuncio, Opus 5.6 queda por encima de Fable 5.2 en las once pruebas publicadas: 57,6 % contra 50,2 % en FrontierCode, 73,0 % contra 68,0 % en Terminal-Bench y 65 contra 62 en el índice de Artificial Analysis, entre otras.

La consecuencia práctica: si hoy pagas Fable 5.2 por calidad en programación o agentes, prueba Opus 5.6 con tus propios casos: el costo por token es la mitad. Hay que medirlo en tus tareas, porque una prueba pública no es tu código, y porque Opus 5.6 estrena el clasificador que bloquea el trabajo de preentrenamiento.

## Cómo comprobar si tu integración se rompe

Si tienes un proyecto en Laravel, Node.js o React que llama a la API de Claude, esto es lo que cambia según las guías de migración de los dos modelos. Las reglas son casi las mismas para Opus 5.6 y Sonnet 5.6.

### Lo que devuelve error 400

- **Razonamiento apagado:** ya no se puede desactivar ni fijar un presupuesto de razonamiento. Hay que omitir el campo `thinking` o enviarlo como `{"type": "adaptive"}`. El único control es el parámetro de esfuerzo (`output_config.effort`).
- **Parámetros de muestreo:** hay que quitar `temperature`, `top_p` y `top_k`.
- **Uso forzado de herramientas:** `tool_choice` solo acepta `auto` o `none`.
- **Prefill:** la lista de mensajes no puede terminar con un turno del asistente escrito por ti.
- **Editar turnos anteriores:** si devuelves bloques de razonamiento, todo lo anterior (prompt de sistema, herramientas y mensajes) debe llegar sin cambios.
- **Retención de datos, solo en Opus 5.6:** el modelo exige retención de datos de 30 días. Si tu organización tiene un acuerdo de retención cero (ZDR) que no lo cubre, las peticiones fallan. Con la retención estándar no cambia nada.

### Lo que no da error pero rompe

- Las respuestas pueden empezar con un bloque `thinking`. El código que lee `content[0].text` falla; hay que buscar el bloque por su `type`.
- El razonamiento se cobra como salida y cuenta dentro de `max_tokens`. Una respuesta puede cortarse por `max_tokens` antes de escribir texto.
- En Sonnet, el esfuerzo por defecto baja de `high` a `medium` frente a Sonnet 5.5: una petición que no lo fija piensa un nivel menos.

### Buscar en tu código

Un primer barrido, desde la raíz del proyecto:

```bash
grep -rnE "claude-(sonnet|opus)-5-5|content\[0\]|temperature|top_p|tool_choice|thinking" \
  --include=*.php --include=*.ts --include=*.js --exclude-dir=node_modules --exclude-dir=vendor .
```

Cada coincidencia es un punto para revisar, no necesariamente un error.

Si tu app trabajaba sin razonamiento, la guía de Sonnet 5.6 recomienda empezar con esfuerzo `low` y subir `max_tokens` en unos 16.000 tokens para programación, agentes y documentos, o en unos 1.024 para clasificadores y chat de soporte. En chat conviene probar antes, porque la respuesta puede tardar más en empezar. Y revisa que tu código maneje las respuestas con `stop_reason: "refusal"`, porque los clasificadores pueden rechazar pedidos que la versión 5.5 respondía.

## Criterio para decidir

- **Si usas Claude en el chat**, no hay nada que hacer: ya tienes los modelos nuevos, y hasta el 3 de enero con más uso si tu plan califica.
- **Si tu app usa Opus 5.5 o Sonnet 5.5 con razonamiento activo** y no toca los parámetros de la lista, el cambio debería ser corto. Pruébalo primero en un ambiente de pruebas.
- **Si tu app depende de respuestas rápidas sin razonamiento**, por ejemplo un bot de WhatsApp o un clasificador, mide la latencia con esfuerzo `low` antes de migrar. La guía misma dice que, si nada es lo bastante rápido, sigas en Sonnet 5.5 sin razonamiento.
- **Si pagas en dólares desde Colombia**, el precio por token es el mismo, pero el razonamiento obligatorio puede subir los tokens de salida. Compara la factura de unos días con tráfico real antes de pasar todo.

## En resumen

1. **Qué pasó:** Anthropic lanzó Claude Opus 5.6 y Sonnet 5.6, más capaces que la versión 5.5 y al mismo precio por token.
2. **Quién lo puede usar:** Sonnet 5.6 es el modelo del plan gratuito; Opus 5.6 está en los planes pagos y en la API.
3. **Qué dicen los datos:** según Anthropic, Opus 5.6 supera a Fable 5.2 en todas las pruebas publicadas, a la mitad del precio por token.
4. **Qué bloquean:** biología, criptografía, preentrenamiento de LLM (solo Opus) y ciberseguridad ofensiva.
5. **Qué hacer hoy:** si usas la API, busca razonamiento apagado, `temperature`, `tool_choice` forzado y lecturas de `content[0]`, ajusta `max_tokens` y prueba antes de pasar a producción.
