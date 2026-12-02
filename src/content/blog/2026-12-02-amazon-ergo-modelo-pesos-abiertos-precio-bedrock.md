---
titulo: 'Amazon Ergo: modelo de pesos abiertos para programar, precio en Bedrock y cómo se compara con Claude'
descripcion: 'Amazon lanzó Ergo, un modelo de 1,1 billones de parámetros con pesos abiertos para programar y agentes. Precio, licencia, resultados y cuándo vale la pena probarlo.'
fecha: 2026-12-02
categoria: ia
michi: nuevo
etiquetas: ['Amazon', 'AWS', 'Amazon Ergo', 'Amazon Bedrock', 'Modelos abiertos', 'Agentes de IA']
formato: carrusel
resumen:
    - 'Amazon lanzó **Ergo**, un modelo de pesos abiertos pensado para programar y para agentes que trabajan solos.'
    - 'Tiene 1,1 billones de parámetros, 55.000 millones activos por token y una ventana de contexto de un millón de tokens.'
    - 'En Bedrock cuesta **1 dólar** por millón de tokens de entrada y 3 de salida. Opus 5.5 cuesta 4 y 20.'
    - 'Es el mejor modelo abierto en las pruebas internas de Amazon, pero sigue lejos de Opus 5.5 y Fable 5.2 en tareas largas.'
    - 'La licencia es gratis y permite uso comercial. Solo las empresas grandes que lo vendan como API necesitan un acuerdo con Amazon.'
    - 'Antes de cambiar de modelo, pruébalo con tus propias tareas: todas las cifras del anuncio son de Amazon.'
fuentes:
    - titulo: 'Amazon: Introducing Amazon Ergo (1 de diciembre de 2026)'
      url: 'https://www.aboutamazon.com/amazon-ergo'
    - titulo: 'AWS News Blog: AWS builds for more ambitious agents (1 de diciembre de 2026)'
      url: 'https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/'
    - titulo: 'AWS: página de producto de Amazon Ergo'
      url: 'https://aws.amazon.com/products/ergo/'
    - titulo: 'Documentación de Amazon Bedrock: Amazon Ergo-1.0'
      url: 'https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html'
    - titulo: 'Hugging Face: ficha del modelo Amazon-FMR/Ergo'
      url: 'https://huggingface.co/Amazon-FMR/Ergo'
    - titulo: 'Amazon Ergo Open-Weights License'
      url: 'https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md'
    - titulo: 'Anthropic: precios de la API de Claude'
      url: 'https://platform.claude.com/docs/en/about-claude/pricing'
---

El 1 de diciembre, en su conferencia re:Invent, Amazon presentó **Amazon Ergo**, un modelo de lenguaje para programación y agentes de IA. Lo llamativo es que Amazon lo publicó con **pesos abiertos**, es decir, que cualquiera puede descargarlo, correrlo en su propia infraestructura y ajustarlo con sus datos. Al mismo tiempo está disponible como servicio en Amazon Bedrock, con un precio por token muy por debajo de los modelos cerrados de Anthropic y OpenAI.

En la propia tabla de Amazon, los rivales abiertos más fuertes son Kimi K3.1 Pro y GLM 5.3. Con Ergo, Amazon entra a esa pelea con un modelo grande y con licencia comercial.

## Qué anunció Amazon

Ergo lo desarrolló el equipo Amazon Frontier Model Research (FMR). Estos son los datos técnicos según la ficha oficial en Hugging Face y la documentación de Bedrock:

| Dato | Valor |
| --- | --- |
| Arquitectura | Mezcla de expertos (MoE): 256 expertos por capa, 8 activos por token, más uno compartido |
| Parámetros | 1,1 billones en total, 55.000 millones activos por token |
| Contexto | 1 millón de tokens |
| Salida máxima | 128.000 tokens |
| Entrada y salida | Solo texto |
| Velocidad en Bedrock | Más de 400 tokens de salida por segundo |
| Modo Turbo | 2.200 tokens por segundo, en vista previa limitada y sin precio anunciado |

Los pesos se pueden descargar en tres precisiones. La versión MXFP4 pesa 626 GB, la MXFP8 1,17 TB y la BF16 2,22 TB. Amazon dice que los motores de inferencia SGLang y vLLM lo soportan desde el primer día.

## Cuánto cuesta en Bedrock

Precios en dólares por millón de tokens, según la documentación de Bedrock (perfil global) y la de Anthropic:

| Modelo | Entrada | Salida |
| --- | --- | --- |
| Amazon Ergo (perfil global) | 1 | 3 |
| Amazon Ergo (perfil de EE. UU.) | 1,10 | 3,30 |
| Claude Sonnet 5.5 | 2 | 10 |
| Claude Opus 5.5 | 4 | 20 |
| Claude Fable 5.2 | 8 | 40 |

La lectura de caché de Ergo cuesta 0,03 dólares por millón de tokens. En Bedrock se ofrece solo por inferencia entre regiones: el perfil `global.amazon.ergo-1.0`, que puede procesar la solicitud en cualquier región del mundo, o el perfil `us.amazon.ergo-1.0`, que la mantiene en Estados Unidos. No hay inferencia dentro de una sola región. Desde São Paulo y México se accede por el perfil global.

Amazon también dice que en Bedrock Ergo corre sin retención de datos: no guarda tus prompts ni las respuestas, y no los usa para entrenar.

## Qué tan bueno es, con los números de Amazon

Amazon publicó una tabla con 12 pruebas. Ojo: la mayoría de resultados los corrió la propia Amazon y tres pruebas (las FMR-Bench) son internas.

| Prueba | Ergo | Kimi K3.1 Pro | Opus 5.5 | Fable 5.2 |
| --- | --- | --- | --- | --- |
| DeepSWE | 74,2 | 77,9 | 71,3 | 75,2 |
| Terminal-Bench 4.0 | 46,2 | 63,3 | 65,2 | 65,2 |
| FMR-Bench AI SWE (interna) | 65,4 | 58,6 | 85,3 | 78,7 |
| FMR-Bench Ultra Long Horizon (interna) | 20,5 | 13,1 | 60,1 | 72,6 |

Lo que dicen los números:

- **Entre los modelos abiertos**, Ergo gana en las pruebas internas de Amazon, pero Kimi K3.1 Pro lo supera en varias públicas, como DeepSWE y Terminal-Bench 4.0. Amazon lo reconoce a su manera: dice que Ergo es primero entre los modelos abiertos **de Estados Unidos** en las siete pruebas de programación y primero o segundo entre todos los abiertos.
- **Frente a los cerrados actuales**, la distancia es grande en tareas largas. En Ultra Long Horizon, Ergo resuelve 20,5 % y Fable 5.2, 72,6 %. En DeepSWE sí queda cerca, e incluso por encima de Opus 5.5.
- **En costo por tarea**, Amazon dice que en AI SWE Ergo tarda en promedio 14,3 minutos y cuesta 1,41 dólares por tarea, frente a 21,7 minutos y 1,58 dólares de Kimi K3.1 Pro. En el blog de AWS, Matt Wood añade que frente a Opus 5.5 completó tareas 3,5 veces más rápido y a una décima parte del costo.

La ficha del modelo reconoce sus límites: no lee imágenes, siempre razona (gasta más tokens de salida en tareas simples), acierta menos al primer intento que los mejores modelos cerrados y rinde menos en conocimiento general.

## La licencia, en concreto

Ergo no usa Apache 2.0 ni MIT, sino una licencia propia, la Amazon Ergo Open-Weights License. Leída completa, dice esto:

- Es **gratis** y permite usar, modificar, redistribuir y vender productos con el modelo.
- Hay que incluir la licencia en las copias y cumplir una política de uso aceptable que prohíbe, entre otras cosas, el fraude, el spam y atacar sistemas ajenos.
- Si tu empresa, sumando sus filiales, factura **más de 20 millones de dólares** en 12 meses y quiere vender acceso a Ergo como API o servicio de modelos para terceros, necesita un acuerdo aparte con Amazon. La cláusula no aplica al uso interno ni a usar Ergo como parte de las funciones de tu propio producto.
- Prohíbe intentar reconstruir los datos con los que se entrenó.
- La política aclara que el modelo no está pensado para menores de 18 años y que quien lo despliega debe informar los riesgos a sus usuarios.

Para casi cualquier pyme o desarrollador independiente, la cláusula de los 20 millones no aplica.

## Cuándo vale la pena probarlo

Esto es análisis a partir de los datos publicados.

**Si usas un modelo grande para tareas rutinarias de código.** Corregir pruebas, hacer refactorizaciones pequeñas o generar endpoints de un CRUD en Laravel o Node.js son tareas donde un modelo barato puede bastar. Con Ergo a 1 y 3 dólares, frente a 4 y 20 de Opus 5.5, la diferencia se nota rápido. Un ejemplo inventado para ilustrar la cuenta: una tarea que consuma 200.000 tokens de entrada y 20.000 de salida costaría unos 0,26 dólares con Ergo, 0,60 con Sonnet 5.5 y 1,20 con Opus 5.5. Ojo: como Ergo siempre razona, en la práctica puede usar más tokens de salida que otros modelos para la misma tarea. Mide con tus casos.

**Si tus tareas son largas y abiertas, no cambies todavía.** Migrar un módulo completo, depurar algo que nadie entiende o trabajar horas sin supervisión es justo donde Ergo queda más lejos de Fable 5.2 y Opus 5.5, según la misma tabla de Amazon. Un modelo barato que falla y obliga a revisar todo no sale barato.

**Si tus clientes exigen saber dónde se procesan los datos.** El perfil global de Bedrock puede atender la solicitud en cualquier región. Si un contrato o una política interna te exige controlar el país donde se procesa la información, tendrías que usar el perfil de Estados Unidos o alojar el modelo tú mismo, y revisar si eso cumple lo que te piden.

**Si pensabas alojarlo en tu VPS, olvídalo.** Con 626 GB en su versión más liviana, Ergo necesita servidores con varias GPU de centro de datos. Desde un VPS de Debian o un hosting compartido, la vía realista es Bedrock.

A diferencia de [Qwen4 Max de Alibaba](/blog/qwen4-max-alibaba-precio-api-claude-gemini/), que también llegó con precio bajo, Ergo sí tiene pesos abiertos: no dependes de un solo proveedor para usarlo.

## Cómo probarlo desde tu código

Bedrock expone Ergo con una API compatible con la de OpenAI, así que puedes probarlo con el SDK de OpenAI cambiando la URL base y el modelo. Primero generas una clave de API de Bedrock en la consola de AWS. Este ejemplo sigue el de la documentación oficial:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1",
    api_key=os.environ["AWS_BEARER_TOKEN_BEDROCK"],
)

resp = client.chat.completions.create(
    model="global.amazon.ergo-1.0",
    messages=[{"role": "user", "content": "Escribe una función que valide un NIT colombiano."}],
    reasoning_effort="medium",
    max_completion_tokens=8192,
)
print(resp.choices[0].message.content)
```

Dos detalles de la documentación: `max_completion_tokens` debe ser de al menos 8.192, porque el razonamiento consume parte de ese límite, y `reasoning_effort` no acepta `"none"`. Si quieres usarlo dentro de Claude Code, AWS indica que necesitas un proxy de LiteLLM; también es compatible con Codex, Kiro y OpenCode.

Lo práctico es correr 10 o 20 tareas reales de tu proyecto con tu modelo actual y con Ergo, y comparar aciertos y costo. Si dejaste el nombre del modelo como variable de configuración, como sugerimos en la entrada sobre [el retraso del próximo modelo de Anthropic](/blog/anthropic-retrasa-entrenamiento-nuevo-modelo-enero/), la prueba es cambiar una línea.

## En resumen

1. Amazon lanzó Ergo el 1 de diciembre: un modelo de pesos abiertos para programar, con 1,1 billones de parámetros y un millón de tokens de contexto.
2. En Bedrock cuesta 1 y 3 dólares por millón de tokens de entrada y salida; los pesos se descargan gratis.
3. Es el mejor abierto en las pruebas internas de Amazon, pero los modelos cerrados le sacan mucha ventaja en tareas largas.
4. La licencia permite uso comercial; solo las empresas grandes que lo vendan como API necesitan un acuerdo aparte.
5. Pruébalo con tareas rutinarias de tu proyecto y mide antes de cambiar.
