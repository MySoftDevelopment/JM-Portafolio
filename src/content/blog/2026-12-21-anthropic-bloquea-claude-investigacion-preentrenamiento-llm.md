---
titulo: 'Anthropic bloqueará en su próximo Opus la ayuda para preentrenar LLM: qué cambia si usas Claude'
descripcion: 'Desde su próximo Opus, Claude no ayudará con datos, tokenizadores, arquitecturas ni optimizadores para preentrenar LLM. Qué queda por fuera y cómo preparar tu app.'
fecha: 2026-12-21
categoria: ia
michi: piensa
etiquetas: ['Anthropic', 'Claude', 'Claude Opus', 'LLM', 'Seguridad de IA', 'API de Claude']
formato: carrusel
resumen:
    - 'Desde su **próximo Opus**, Anthropic bloqueará el trabajo de preentrenamiento de modelos de lenguaje: datos, tokenizadores, arquitecturas, optimizadores y escalamiento.'
    - 'No toca la programación normal ni el machine learning de otros modelos, como detección de fraude o recomendaciones. Casi todo el aprendizaje por refuerzo sigue permitido, por ahora.'
    - 'Los bloqueos serán visibles. En las apps de Claude el trabajo pasa solo a un modelo anterior; en la [API](a pe i) tienes que activar el respaldo tú.'
    - 'Anthropic reconoce que habrá **falsos positivos**, sobre todo en trabajo cercano a entrenar modelos.'
    - 'Si tu app llama a Claude, revisa ya que tu código detecte las respuestas con **refusal** y que tenga un modelo de respaldo.'
fuentes:
    - titulo: 'Anthropic, Sam McCandlish: Expanding our safeguards on AI research (18 de diciembre de 2026)'
      url: 'https://www.anthropic.com/news/expanding-safeguards-ai-research'
    - titulo: 'Claude Platform Docs: Refusals and fallback'
      url: 'https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback'
    - titulo: 'Claude Platform Docs: Server-side fallback'
      url: 'https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback'
    - titulo: 'Claude Platform Docs: Refusal categories'
      url: 'https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories'
    - titulo: 'Claude Platform Docs: Fallback models'
      url: 'https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models'
---

El 18 de diciembre Anthropic anunció que su **próximo modelo Opus** no va a ayudar con investigación sobre el preentrenamiento de modelos de lenguaje grandes (LLM), la primera etapa para construir un modelo como el propio Claude. El texto lo firma Sam McCandlish, cofundador de la empresa y su Responsible Scaling Officer. Además, la empresa reveló algo que había pasado casi desapercibido: desde Claude Fable 5.2, que salió en noviembre (lo contamos en [esta entrada](/blog/claude-fable-5-2-mythos-precio-novedades/)), entrena sus modelos públicos de forma que mejoren más despacio en ese tipo de trabajo.

La meta declarada es que los modelos que vende no avancen mucho más allá de lo que hoy hace Claude Opus 5.5 en investigación de LLM. La empresa admite que la medida será impopular. El hilo que criticó el anuncio en Hacker News, titulado «Anthropic se está volviendo una de las mayores amenazas a la libertad científica», tenía unos 2.900 puntos y más de 950 comentarios el 21 de diciembre.

## Qué anunció Anthropic

Son dos medidas distintas.

**1. Bloqueos con respaldo, desde el próximo Opus.** Claude rechazará el trabajo sobre:

- Datos de preentrenamiento de LLM.
- Tokenizadores.
- Arquitecturas de modelos.
- Optimizadores.
- Escalamiento, en modelos de cualquier tamaño.

Cuando un bloqueo salte, el usuario lo verá. En las apps de Anthropic el trabajo pasará solo a un modelo anterior de Claude; en la API, el desarrollador tiene que activar ese respaldo. Los bloqueos aplican a todos los usuarios por defecto, porque, según la empresa, muchas veces no sabe quién está detrás de una solicitud.

**2. Cambios en el entrenamiento, desde Fable 5.2.** No dependen de lo que pidas: van dentro del modelo y limitan cuánto mejora cada versión nueva en métodos de preentrenamiento, arquitecturas y kernels (el código de bajo nivel que corre en las GPU). Según pruebas internas de Anthropic, sin verificación externa, Fable 5.2 quedó igual de honesto que una versión sin esos cambios y dentro del margen de ruido en alucinaciones, programación general y machine learning tradicional.

| | Bloqueos | Cambios de entrenamiento |
| --- | --- | --- |
| Desde cuándo | Próximo modelo Opus | Claude Fable 5.2 (noviembre) |
| Cómo funcionan | Se activan con ciertas solicitudes y pasan a un modelo anterior | Siempre activos, dentro del modelo |
| Qué cubren | Datos, tokenizadores, arquitecturas, optimizadores y escalamiento de LLM | Métodos de preentrenamiento, arquitecturas y kernels |
| ¿Se notan? | Sí, son visibles | No hay aviso: el modelo simplemente sabe menos de eso |

### Qué queda por fuera

- La programación y el machine learning con modelos que no son LLM: modelos financieros, sistemas de recomendación, herramientas contra el fraude.
- La mayoría del trabajo de aprendizaje por refuerzo (RL) y de kernels en el próximo Opus. Anthropic avisa que espera agregar más bloqueos en modelos futuros, **posiblemente también al RL**.
- Kernels para otros usos, como el código de GPU para videojuegos: por eso ahí usa cambios de entrenamiento y no bloqueos.

La empresa también reconoce que los bloqueos no serán perfectos: frenarán investigación legítima y a veces trabajo que no tiene nada que ver, sobre todo si está cerca del entrenamiento de modelos. Dice que está trabajando en hacerlos más precisos, pero no menciona un proceso para apelar ni un programa de excepciones.

## Por qué lo hace

El argumento gira alrededor de los **multiplicadores de cómputo**: mejoras en los algoritmos que permiten lograr la misma capacidad con menos chips. Uno mediano puede reducir a la mitad los chips necesarios, y se acumulan: tres que reducen a la mitad dividen la necesidad entre ocho. A diferencia de los chips, que salen de pocas fábricas, estas ideas se difunden por artículos, filtraciones, código compartido o gente que cambia de trabajo, y no se pueden recoger.

Anthropic ve tres riesgos: modelos potentes sin filtros contra armas biológicas o ciberataques, un ciclo de modelos que mejoran modelos fuera del control humano y que los laboratorios chinos alcancen a los estadounidenses, que según el texto rara vez les llevan más de seis a 12 meses.

Sus modelos internos de investigación **no tienen estos límites**. Su explicación: lo que descubra un modelo propio lo puede proteger y frenar; lo que descubra un cliente, no. Como contrapeso cuenta que retrasó al menos seis semanas su próximo gran preentrenamiento (lo explicamos en [esta entrada](/blog/anthropic-retrasa-entrenamiento-nuevo-modelo-enero/)), que prueba una espera de 14 días antes de usar un modelo nuevo para investigación de capacidades y que apoya leyes con esperas de 60 a 90 días para todos los laboratorios.

El texto también admite que en junio una salvaguarda **debilitaba las respuestas de Claude sin avisarle al usuario**, algo que la empresa ahora llama «la decisión equivocada». Esta vez los bloqueos serán visibles.

## Qué cambia según lo que hagas con Claude

Esto es análisis a partir del anuncio.

- **Si haces desarrollo web o móvil** (Laravel, Node.js, React, Expo): en principio nada. Un CRUD, una API REST, una migración de base de datos o un componente no tocan ninguno de los cinco temas bloqueados.
- **Si integras IA en tu producto** (un chatbot, búsqueda con RAG, clasificar tickets): llamar a un modelo por API, armar prompts o indexar documentos no es preentrenar un LLM. Aun así, el anuncio advierte que los falsos positivos serán más probables en trabajo relacionado con entrenar LLM.
- **Si preentrenas modelos de lenguaje**, aunque sean pequeños, para una tesis o un producto propio: aquí sí vas a notar la diferencia. Elegir un tokenizador, comparar optimizadores o decidir cuántos datos usar según el tamaño del modelo cae justo en lo bloqueado, y el anuncio dice que aplica a modelos de todos los tamaños. El ajuste fino (fine-tuning) no aparece en la lista, pero está lo bastante cerca como para esperar algún falso positivo.

El criterio práctico: si tu trabajo es de la tercera clase, no esperes que el próximo Opus sea mejor que los modelos actuales en eso. Por diseño, la ayuda que recibas para esa parte va a venir de un modelo anterior o de herramientas de otra empresa.

## Prepara tu app para las negativas

Si tu producto llama a la API de Claude, este anuncio es un buen momento para revisar cómo maneja las negativas, porque la documentación de Anthropic deja claros varios detalles que se pasan por alto:

- Una negativa de los clasificadores de seguridad llega con **HTTP 200**, no como error. Tus manejadores de errores y reintentos automáticos no la ven.
- Se reconoce porque `stop_reason` vale `refusal`, y `stop_details` puede traer una categoría y una explicación (pueden venir en `null`).
- La documentación ya lista una categoría llamada `frontier_llm`, junto a `cyber`, `cryptanalysis`, `bio` y `reasoning_extraction`. Anthropic no ha dicho si los bloqueos nuevos usarán esa misma categoría, así que tu código debe manejar cualquier valor, incluso uno que no hayas visto.
- Una negativa a mitad de respuesta se cobra, y cualquier solicitud rechazada cuenta contra tus límites de uso.

### 1. Detecta la negativa antes de leer la respuesta

En TypeScript, con el SDK oficial, el patrón que muestra la documentación es este:

```ts
const response = await client.messages.create({
    model: 'claude-opus-5-5',
    max_tokens: 1024,
    messages: [{ role: 'user', content: pregunta }],
});

if (response.stop_reason === 'refusal') {
    // Descarta cualquier salida parcial
    console.log(response.stop_details?.explanation ?? 'La solicitud fue rechazada.');
} else {
    for (const block of response.content) {
        if (block.type === 'text') console.log(block.text);
    }
}
```

En PHP, con el SDK oficial, la comprobación es `$response->stopReason === 'refusal'`.

### 2. Activa el respaldo en el servidor

El respaldo del lado del servidor está en beta. Con el encabezado `anthropic-beta: server-side-fallback-2026-07-01` y el campo `fallbacks: "default"`, la API repite la solicitud rechazada en el modelo que Anthropic recomienda para esa categoría, dentro de la misma llamada:

```ts
const response = await client.beta.messages.create({
    model: 'claude-opus-5-5',
    max_tokens: 1024,
    fallbacks: 'default',
    messages: [{ role: 'user', content: pregunta }],
    betas: ['server-side-fallback-2026-07-01'],
});
console.log(response.model); // el modelo que respondió de verdad
```

Para Claude Opus 5.5, los modelos de respaldo permitidos son `claude-opus-5` y `claude-opus-4-8`. Claude Haiku 5.5 no tiene respaldo del lado del servidor. El modelo de respaldo puede ser menos capaz y tampoco lee el razonamiento del modelo que se negó, así que conviene registrar por separado cuántas respuestas vinieron de él.

La documentación recomienda además configurar el respaldo en cada solicitud y cubrir reintentos, trabajos en segundo plano y subagentes. En Laravel, eso incluye los jobs de la cola que llaman a Claude.

## En resumen

1. **Qué pasó:** Anthropic bloqueará en su próximo Opus el trabajo sobre datos, tokenizadores, arquitecturas, optimizadores y escalamiento de LLM, y desde Fable 5.2 entrena sus modelos para que mejoren más despacio en eso.
2. **Qué no cambia:** la programación general y el machine learning con modelos que no son LLM. Casi todo el RL sigue abierto, pero podría bloquearse más adelante.
3. **Quién lo nota:** quien preentrena modelos de lenguaje, y quien caiga en un falso positivo cerca de ese tema.
4. **Qué hacer si usas la API:** revisa `stop_reason`, maneja cualquier categoría de negativa, activa el respaldo y mide cuántas respuestas vienen del modelo de respaldo.
5. **Qué falta saber:** la fecha del próximo Opus, cómo se configurará el respaldo para estos bloqueos en la API y si habrá forma de apelar.
