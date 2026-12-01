---
titulo: 'Anthropic frena su próximo modelo hasta enero: qué anunció Dario Amodei y qué cambia si usas Claude'
descripcion: 'Anthropic retrasó al menos seis semanas el preentrenamiento de su próximo modelo para reforzar su seguridad. Qué anunció, qué pide a los gobiernos y qué cambia para ti.'
fecha: 2026-12-01
categoria: ia
michi: piensa
etiquetas: ['Anthropic', 'Claude', 'Dario Amodei', 'OpenAI', 'Regulación de IA', 'Seguridad de IA']
formato: reel
resumen:
    - 'Anthropic retrasó **al menos seis semanas** el preentrenamiento de su próximo modelo: pasa de noviembre a enero.'
    - 'Dario Amodei dice que no hubo ningún incidente. Quieren proteger mejor los pesos del modelo y mejorar su alineación antes de entrenarlo.'
    - 'Movieron más de 100 personas de los equipos que mejoran los modelos a seguridad y alineación, y corrigieron más de **18.000** fallas internas.'
    - 'Amodei propone cinco principios para una ley de IA, entre ellos una espera de 60 a 90 días antes de usar un modelo nuevo para crear el siguiente.'
    - 'Si usas Claude, nada cambia hoy: Fable 5.2 y Opus 5.5 siguen igual. Lo que no conviene es planear tu producto contando con un modelo nuevo pronto.'
fuentes:
    - titulo: 'Dario Amodei: We Must Pace the Frontier, Part 2 (noviembre de 2026)'
      url: 'https://darioamodei.com/post/we-must-pace-the-frontier-part-2'
    - titulo: 'Dario Amodei: We Must Pace the Frontier (septiembre de 2026)'
      url: 'https://darioamodei.com/post/we-must-pace-the-frontier'
    - titulo: 'OpenAI: People must remain in control of the future (30 de noviembre de 2026)'
      url: 'https://openai.com/index/people-must-remain-in-control-of-the-future/'
    - titulo: 'CNBC: Anthropic delays pretraining of next AI model until January (30 de noviembre de 2026)'
      url: 'https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html'
---

El lunes 30 de noviembre, Dario Amodei, director ejecutivo de Anthropic, publicó un ensayo largo en su sitio personal con un anuncio que pocas veces se ve en esta industria: la empresa **retrasó al menos seis semanas el preentrenamiento de su próximo modelo**, de noviembre a enero. El motivo, según él, es darse tiempo para proteger mejor los pesos del modelo y mejorar su alineación antes de entrenar una generación más potente.

El mismo día, Sam Altman y Greg Brockman publicaron en el blog de OpenAI un texto que pide estándares comunes entre laboratorios para limitar hasta dónde llega la superinteligencia.

## Qué anunció Anthropic

El ensayo se titula *We Must Pace the Frontier, Part 2* y es la continuación del que Amodei publicó en septiembre. Los hechos que trae sobre la propia empresa son estos:

- **El retraso.** El preentrenamiento del siguiente modelo pasa de noviembre a enero, «al menos seis semanas». Amodei aclara que **no se debió a ningún incidente** de seguridad ni a la sospecha de uno: dice que lo hicieron por iniciativa propia. Si en enero no están satisfechos con el avance, lo alargarán.
- **Lo que no se detuvo.** La investigación interna a menor escala sigue. Según el ensayo, eso les permite recuperar parte del tiempo, «pero lejos de todo».
- **Gente movida de equipo.** En los últimos meses pasaron decenas de personas técnicas de los equipos de aprendizaje por refuerzo, preentrenamiento e inferencia a proyectos de alineación, seguridad, monitoreo y salvaguardas, y ahora están moviendo **más de 100** más.
- **Seguridad interna.** Montaron clústeres de cómputo muy restringidos, diseñados para que sea mucho más difícil robar los pesos de los modelos, y ya los exigen para entrenar y ejecutar sus modelos más sensibles. Además, dicen haber encontrado y corregido **más de 18.000 fallas de seguridad** en sus sistemas internos, y aclaran que esa cifra es representativa de lo que la búsqueda de vulnerabilidades con IA está encontrando en toda la industria.
- **Menos dependencias.** Están reemplazando todas las dependencias de terceros que puedan por software propio, cuya construcción, dicen, aceleró Claude.
- **Una espera antes de usar cada modelo nuevo.** Como experimento, durante los primeros 14 días después de entrenar un modelo que supere el estado del arte, no lo usarán en investigación para mejorar las capacidades de modelos futuros. Sí lo pueden usar en trabajo de seguridad y alineación.

El ensayo también recuerda que hace poco pausaron el lanzamiento general de nuevos modelos de frontera, «retrasando algunos lanzamientos», hasta mejorar sus clasificadores contra el mal uso, y que limitaron el uso interno de un modelo mientras seguían probándolo.

## Los cinco principios que pide convertir en ley

La otra mitad del texto es una propuesta legislativa. Amodei plantea cinco elementos que, en su opinión, debería tener una ley de seguridad de IA:

| Principio | Qué propone |
| --- | --- |
| Evaluación de riesgos | Obligatoria cada vez que una empresa empiece a entrenar o a usar internamente un modelo de frontera, no solo al lanzarlo, y con reporte público de incidentes graves |
| Pruebas y auditoría | Pruebas obligatorias por agencias del gobierno o terceros con licencia, con poder para bloquear lanzamientos y entrenamientos que representen un riesgo inaceptable |
| Evaluadores integrados | Evaluadores independientes con acceso parecido al de un empleado dentro de cada laboratorio, al estilo de la supervisión bancaria |
| Límite de velocidad | Una espera de 60 a 90 días, ampliable, antes de usar un modelo mucho más capaz para mejorar al siguiente, para evitar la automejora recursiva completa |
| Ritmo de la frontera | Que una agencia como CAISSI fije umbrales de capacidad y bloquee modelos que los superen sin cumplir requisitos de seguridad |

Dice que estas reglas deberían aplicar solo a las empresas en la frontera o cerca de ella, que una ley federal debería ser un piso y no un techo para las leyes estatales, y que cumplirla no debería eximir de responsabilidad civil. También pide al Congreso de Estados Unidos aprobar tres proyectos sobre control de exportación de chips: MATCH, AI OVERWATCH y Chip Security.

## Qué dijo OpenAI el mismo día

El texto de Altman y Brockman es más corto y menos concreto. Propone dos principios: límites, que pueden cambiar con el tiempo, a qué tan inteligente puede ser la superinteligencia frente a las personas, y que pasar cada umbral de capacidad exija demostrar salvaguardas suficientes. Para medir la capacidad propone usar la perplejidad, que llaman «la aproximación más cercana al coeficiente intelectual de un modelo», junto con otras evaluaciones, y se compromete a publicar su avance en esa métrica.

OpenAI también revela que en septiembre **pausó el entrenamiento y la evaluación de sus modelos más capaces** para hacer trabajo de seguridad, «con un costo competitivo real». Amodei, por su parte, aplaude en su ensayo esa métrica de OpenAI como un paso hacia una vara común.

Según CNBC, la acción de Anthropic cerró el lunes con un alza de casi 16 % y volvió a superar los 100 dólares por primera vez desde su [debut en Nasdaq](/blog/anthropic-debut-bolsa-precio-83-dolares-nasdaq/).

## Lo que el anuncio no dice

Esto es análisis a partir de lo publicado.

- **No hay nombre ni fecha de lanzamiento.** El ensayo no dice cómo se llamará el próximo modelo ni cuándo saldría. Solo fija cuándo empezaría el preentrenamiento. Entre el preentrenamiento y un lanzamiento hay meses de ajuste y pruebas, y Anthropic acaba de decir que esas pruebas ahora son más exigentes.
- **Los umbrales siguen sin cifras.** Ni Amodei ni OpenAI dicen qué capacidad concreta activaría un bloqueo. Amodei deja la tarea a una agencia y OpenAI a un estándar entre laboratorios que todavía no existe.
- **Casi todo es voluntario.** El mismo ensayo aclara que la mayoría de pasos son «experimentos» y no compromisos permanentes. La espera de 14 días, por ejemplo, es mucho más corta que los 60 a 90 días que él mismo propone para la ley.
- **Seis semanas parecen poco, pero no lo son en este mercado.** Amodei lo justifica así: las empresas estadounidenses de frontera rara vez se llevan más de unos meses entre sí. El retraso es un costo real frente a la competencia, aunque no frene a nadie más.

## Qué cambia si trabajas con Claude

Para quien usa Claude en su trabajo o lo integra por API, el efecto inmediato es **ninguno**: el ensayo no anuncia cambios en los modelos actuales, así que Claude Fable 5.2, Mythos 5.2 y Opus 5.5 siguen como estaban. Lo que cambia es el horizonte. Si estabas aplazando una decisión de producto a la espera de «el próximo Claude», el anuncio es una señal para dejar de esperar:

- **Construye con lo que hay.** Si Fable 5.2 u Opus 5.5 ya resuelven tu caso, no tiene sentido frenar un proyecto por un modelo cuyo entrenamiento ni siquiera empieza antes de enero. Si leíste nuestra entrada sobre [Fable 5.2 y Mythos 5.2](/blog/claude-fable-5-2-mythos-precio-novedades/), los criterios para elegir entre ellos siguen vigentes.
- **Mantén tu código independiente del modelo.** Que el nombre del modelo sea una variable de configuración y no un texto regado por el código. Así, cuando salga una versión nueva, de Anthropic o de otro proveedor, cambiarla es una línea y una ronda de pruebas.
- **Ten un plan B de proveedor.** Si tu producto depende de un solo modelo de un solo proveedor, cualquier pausa, cambio de precio o caída te toca directo. Probar tus prompts principales en un segundo proveedor cuesta poco y te da margen.

Hay un dato del ensayo que sirve más allá de Anthropic: las **18.000 fallas** que encontraron con IA en sus propios sistemas, y la decisión de reemplazar dependencias de terceros por código propio. Este año ya vimos un [gusano en npm que se propagaba por GitHub](/blog/testmetest-gusano-npm-github/) y el [hackeo a 1Password a través de una cuenta de GitHub](/blog/1password-hackeo-github-datos-clientes/). La lección para un proyecto pequeño no es reescribir todo, que no es realista, sino revisar cuántas dependencias tienes, quitar las que ya no usas y correr `npm audit` o `composer audit` como parte del despliegue.

## En resumen

1. Anthropic retrasó al menos seis semanas, hasta enero, el preentrenamiento de su próximo modelo, sin que mediara un incidente.
2. Movió más de 100 personas adicionales a seguridad y alineación, y dice haber corregido más de 18.000 fallas internas.
3. Amodei propone cinco principios para una ley de IA, incluida una espera de 60 a 90 días antes de usar un modelo nuevo para mejorar el siguiente.
4. OpenAI pidió el mismo día límites comunes entre laboratorios y reveló que pausó su propio entrenamiento en septiembre.
5. Si usas Claude, nada cambia hoy: construye con los modelos actuales y deja tu código listo para cambiar de modelo sin dolor.
