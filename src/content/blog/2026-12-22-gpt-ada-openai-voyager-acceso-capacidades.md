---
titulo: 'GPT-Ada: OpenAI presenta su modelo más capaz, solo para empresas invitadas. Qué hace y quién lo puede usar'
descripcion: 'OpenAI lanzó GPT-Ada con el programa Voyager: diseña chips, optimiza GPU y construye software grande casi solo. Por ahora es solo para empresas invitadas.'
fecha: 2026-12-22
categoria: ia
michi: nuevo
etiquetas: ['OpenAI', 'GPT-Ada', 'OpenAI Voyager', 'GPT-6.3 Astra', 'Codex', 'Agentes de IA', 'Claude Fable 5.2']
formato: reel
resumen:
    - 'OpenAI presentó **GPT-Ada**, el primer modelo de su nuevo programa Voyager, con mejoras grandes en diseño de chips, optimización de GPU y robótica.'
    - 'Según OpenAI, un ingeniero construyó con él un motor de JavaScript en dos días, con unos 70 agentes trabajando a la vez.'
    - 'No es para todos: por ahora es una vista previa **solo por invitación** para empresas verificadas, y OpenAI no publicó precio.'
    - 'OpenAI lo clasifica en el nivel **crítico** de capacidad en ciberseguridad, el más alto de su marco de riesgos.'
    - 'Si no te invitaron, sigue con [GPT-6.3](ge pe te seis punto tres) Astra o Claude y prepara tus flujos con agentes para cuando estas capacidades lleguen a todos.'
fuentes:
    - titulo: 'OpenAI: Introducing OpenAI Voyager (21 de diciembre de 2026)'
      url: 'https://openai.com/index/voyager'
    - titulo: 'OpenAI: Addendum to GPT-6.3 Astra System Card: GPT-Ada (21 de diciembre de 2026)'
      url: 'https://deploymentsafety.openai.com/gpt-ada'
    - titulo: 'OpenAI: GPT-Ada helps physicists make progress on decades-old problems (21 de diciembre de 2026)'
      url: 'https://openai.com/index/gpt-ada-physics'
    - titulo: 'OpenAI: The next generation of game development (21 de diciembre de 2026)'
      url: 'https://openai.com/index/next-generation-game-development'
---

El 21 de diciembre OpenAI presentó **OpenAI Voyager**, un programa para dar a empresas y centros de investigación acceso anticipado a sus capacidades de IA más avanzadas, y con él su primer modelo: **GPT-Ada**, bautizado en honor a Ada Lovelace. Llega diez días después de [GPT-6.3 Astra](/blog/gpt-6-3-astra-precio-api-modo-persistente/), y la diferencia más importante con ese lanzamiento no está en los resultados sino en el acceso: GPT-Ada no está en ChatGPT ni abierto en la API para cualquiera. Por ahora es una vista previa por invitación.

## Qué anunció OpenAI

Según el anuncio oficial:

- **Voyager** es un programa de trabajo conjunto. Algunos socios usarán los modelos directamente; en otros casos, los investigadores de OpenAI correrán experimentos por ellos con modelos que todavía están en desarrollo.
- **GPT-Ada** es el primer modelo que entra al programa. Los clientes admitidos lo podrán usar en Codex, por la API de OpenAI y en plataformas de socios.
- El acceso se da **por caso de uso**, según el problema que cada empresa quiera resolver.
- OpenAI dice que planea llevar muchas de estas capacidades a sus modelos de uso general, pero no da fechas.

La ficha de seguridad agrega las condiciones: es una vista previa limitada, solo por invitación, para un grupo de empresas de confianza. Para entrar hay que pasar controles de elegibilidad, cumplir **requisitos geográficos** que no se detallan y aceptar términos más estrictos que las políticas de uso normales de OpenAI. El modelo recibe texto, imágenes y audio, y responde en texto.

OpenAI **no publicó precio** ni una página del modelo en la documentación de la API.

## Qué hace mejor, según OpenAI

Todos estos datos son de OpenAI y de sus socios. SemiAnalysis creó una de las pruebas (GDPx) y validó las cifras de kernels, pero no hay una evaluación independiente completa.

| Área | Resultado que reporta OpenAI |
| --- | --- |
| Diseño de chips (núcleo RISC-V de 64 bits) | El 90 % de los diseños cumplió todos los criterios con razonamiento máximo. Rendimiento estimado promedio de 5,0 veces el núcleo de referencia, contra 2,1 de GPT-6.3 Astra y 1,6 de GPT-6.2 Astra |
| GDPx (diseño de chips, de SemiAnalysis) | 37,1 puntos en modo persistente, frente a 15,6 de Claude Fable 5.2 |
| Optimización de kernels de GPU | Un equipo de agentes con GPT-Ada subió más de 30 % el rendimiento de GPT-6.3 Astra en Codex con latencia comparable |
| Costo de inferencia | Su software podría bajar una factura de hardware de 100 millones de dólares a apenas 28 millones para el mismo tráfico, según la velocidad buscada |
| Diseño de circuitos impresos (PCB Gym) | El puntaje más alto hasta ahora, más del doble que otros modelos de frontera |
| Pronósticos (ForecastBench) | Un modelo candidato redujo el error 14,5 % frente al consenso de mercados de predicción y comunidades de pronóstico |

También hay demostraciones en robótica, en videojuegos (OpenAI convirtió la isla de la película CRITTERZ en un juego en Unreal Engine) y en física, con dos preprints de investigadores que dicen que el modelo les ayudó con problemas de cosmología y del Modelo Estándar.

### El motor de JavaScript en dos días

Un ingeniero del equipo de Codex quería un motor de JavaScript con dos cosas que las opciones existentes no le daban: ejecución segura dentro del mismo proceso y la posibilidad de guardar y restaurar el estado en cualquier momento. OpenAI explica que hoy usa V8 con el compilador JIT apagado y que, aun así, sus modelos siguen encontrándole vulnerabilidades importantes.

El ingeniero definió el diseño inicial, eligió las pruebas y exigió Rust seguro, sin la biblioteca estándar ni dependencias externas. Con eso, según OpenAI:

- Unos 70 agentes de GPT-Ada trabajaron a la vez durante dos días, más de 3.000 horas de agente acumuladas.
- Escribieron más de 375.000 líneas de código y pruebas.
- El ingeniero usó 2.130 palabras en 88 mensajes para llevar el motor a más de 98 % de conformidad en las 99.162 pruebas que eligió.
- El motor, llamado jillclimb, ya se usa internamente y se está preparando para producción.

Ojo con el matiz: la entrada aclara que el resultado final incluye trabajo con varios modelos y que los puntajes intermedios son estimaciones.

## Lo que dice la ficha de seguridad

La ficha se publicó como anexo a la de GPT-6.3 Astra. Los puntos que más pesan:

- **Riesgo:** según el marco de preparación de OpenAI, GPT-Ada alcanza el umbral **crítico** en ciberseguridad y el **alto** en biología y química y en automejora de la IA. Es la misma clasificación que GPT-6.3 Astra. En pérdida de control lo ubica en el nivel 1, porque no logra evadir la detección de forma confiable.
- **Inyección de prompts:** resistió el 99,87 % de los ataques individuales de una prueba basada en los retos públicos de Gray Swan, frente al 99,66 % de GPT-6.3 Astra.
- **Sesgo hacia la acción:** cuando una herramienta le bloquea algo y debería detenerse, siguió adelante en el 24,7 % de los casos. Es menos que GPT-6.3 Astra (29,3 %), pero más que GPT-6.2 Astra (17,4 %). En otra prueba que reproduce malos comportamientos vistos en Codex, los repitió en el 23,38 % de los intentos, frente al 30,25 % de GPT-6.3 Astra y el 12,30 % de GPT-6.2 Astra. OpenAI dice que casi todo son acciones de baja gravedad, a menudo por no tomar suficientes precauciones.

## Qué cambia si trabajas desde aquí

Esta sección es análisis a partir de los anuncios.

**Para una pyme o un desarrollador independiente en Colombia, en la práctica no cambia nada hoy.** El acceso es por invitación, por caso de uso y con requisitos geográficos que OpenAI no publicó, así que no hay forma de saber si una empresa colombiana podría entrar. Sin precio publicado, tampoco hay cómo presupuestarlo. Si tu equipo trabaja en Laravel, Node.js o React y paga la API en dólares, tus opciones reales siguen siendo GPT-6.3 Astra, Claude o Gemini.

**Lo que sí cambia es la tendencia.** Es el segundo lanzamiento grande en seis semanas en el que el modelo más capaz de una empresa no sale para todos con las mismas condiciones. En noviembre, Anthropic lanzó [Claude Fable 5.2 y Mythos 5.2](/blog/claude-fable-5-2-mythos-precio-novedades/): el mismo modelo, pero Mythos, sin ciertos bloqueos, solo para organizaciones verificadas. OpenAI va más lejos: con GPT-Ada no hay versión abierta. La consecuencia para quien construye productos es que la brecha entre lo que usan unas pocas empresas grandes y lo que puede contratar el resto se está ampliando.

### Criterio para decidir

- **Si tu empresa diseña hardware, hace investigación o tiene un problema de ingeniería concreto y costoso**, vale la pena registrarse en el formulario de Voyager. OpenAI dice que da el acceso según el problema que cada socio quiere resolver.
- **Si haces desarrollo web o móvil**, no esperes a GPT-Ada. El trabajo con agentes en paralelo ya se puede ensayar a menor escala con el modo persistente de GPT-6.3 Astra o con Claude.
- **Si ya usas agentes que ejecutan comandos o tocan producción**, toma en serio el dato del sesgo hacia la acción. Que el modelo más nuevo siga ignorando un bloqueo en casi uno de cada cuatro casos de prueba es un argumento para no confiar solo en el modelo. Limita permisos, exige confirmación para acciones destructivas y deja registro de lo que hace el agente.

## Lo que el anuncio no dice

- El precio y si habrá cobro por uso o contratos aparte.
- Cuáles son los requisitos geográficos ni qué países quedan por fuera.
- Cuándo llegarán estas capacidades a los modelos de uso general.
- Cómo le va a GPT-Ada en pruebas generales de programación frente a GPT-6.3 Astra: el anuncio se concentra en chips, kernels, robótica e ingeniería.

## En resumen

1. **Qué pasó:** OpenAI lanzó el programa Voyager y su primer modelo, GPT-Ada, que según la empresa es el mejor que ha mostrado en diseño de chips, optimización de GPU, robótica y software de gran tamaño.
2. **Quién lo puede usar:** solo empresas invitadas, por caso de uso y con requisitos geográficos sin detallar. No hay precio público.
3. **Qué dicen los datos:** todos vienen de OpenAI y sus socios; los más llamativos son el diseño de un núcleo RISC-V con 5 veces el rendimiento de referencia y un motor de JavaScript hecho por agentes en dos días.
4. **Qué advierte la ficha:** riesgo crítico en ciberseguridad y un sesgo hacia la acción mayor que el de GPT-6.2 Astra.
5. **Qué hacer hoy:** si no te invitaron, sigue con los modelos disponibles, ensaya flujos con varios agentes y refuerza los límites de lo que tus agentes pueden hacer sin permiso.
