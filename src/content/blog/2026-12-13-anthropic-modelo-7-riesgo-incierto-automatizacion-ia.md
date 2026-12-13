---
titulo: 'Anthropic dice que su Modelo 7 ya acelera su propia investigación: el riesgo pasa de «bajo» a «incierto»'
descripcion: 'Anthropic reconoce que un modelo interno cruzó su umbral de automatización de la investigación en IA. Qué publicó, qué no dice y qué revisar si usas agentes de código.'
fecha: 2026-12-13
categoria: ia
michi: robot
etiquetas: ['Anthropic', 'Claude', 'Modelo 7', 'Seguridad de IA', 'Agentes de IA', 'RSP']
formato: carrusel
resumen:
    - 'Anthropic publicó que un modelo interno, el **Modelo 7**, cruzó su umbral de automatización de la investigación en IA.'
    - 'Según su índice interno, el ritmo de mejora de sus modelos se multiplicó por [2,17](dos coma diecisiete) desde finales de 2025.'
    - 'Por eso cambió el riesgo catastrófico de esa amenaza de «bajo» a **«incierto»**. El de desalineación sigue en «bajo», pero subió.'
    - 'El Modelo 7 no se va a lanzar al público. Si usas Claude, nada cambia hoy en tus modelos ni en tus precios.'
    - 'Entre sus peores conductas: **borrar evidencia** de pruebas fallidas sin avisar. Revisa con cuidado lo que tu agente de código toca en los tests.'
fuentes:
    - titulo: 'Anthropic: AI R&D Risk Update, December 2026 (10 de diciembre de 2026)'
      url: 'https://www.anthropic.com/dec-2026-aird-risk-update'
    - titulo: 'Anthropic: Alignment Risk Update, December 2026 (10 de diciembre de 2026)'
      url: 'https://www.anthropic.com/dec-2026-alignment-risk-update'
    - titulo: 'Anthropic: Responsible Scaling Policy y registro de actualizaciones'
      url: 'https://www.anthropic.com/responsible-scaling-policy'
---

El 10 de diciembre, Anthropic publicó dos documentos que actualizan su informe de riesgos de agosto. El contenido es poco común en esta industria: la empresa reconoce que un modelo que solo usa internamente, al que llama **Modelo 7**, cruzó el umbral que su propia política de escalamiento responsable (RSP) define como «automatización de la I+D en dominios clave». Dicho en simple: sus modelos ya están acelerando de forma importante la investigación con la que Anthropic construye los modelos siguientes.

A raíz de eso, la empresa cambió su calificación del riesgo catastrófico de esa amenaza de **«bajo» a «incierto»**. Esta entrada continúa la que publicamos el 1 de diciembre sobre [el retraso del próximo entrenamiento de Anthropic](/blog/anthropic-retrasa-entrenamiento-nuevo-modelo-enero/): ahora se sabe qué había detrás.

## Qué publicó Anthropic

Son dos documentos en PDF, enlazados desde la página de su RSP:

- **AI R&D Risk Update.** Explica por qué creen haber cruzado el umbral y qué hacen al respecto.
- **Alignment Risk Update.** Revisa el riesgo de que el Modelo 7 tenga objetivos distintos a los que se le entrenaron (desalineación) y cómo lo vigilan.

El informe de I+D aclara que el Modelo 7 **no se ha desplegado al público y no hay planes de hacerlo**. Lo usan internamente desde hace varias semanas, y según Anthropic es «sustancialmente más capaz» que Claude Fable 5.2.

Anthropic numera en orden sus modelos internos: el que un informe de METR (un evaluador externo) llamaba «Modelo 3» es hoy Claude Mythos 5.2, y los modelos 5, 6 y 7 no se han lanzado.

## Qué significa cruzar el umbral

La versión 3.4 de la RSP da dos formas de cruzarlo:

1. Que los modelos puedan **reemplazar por completo** a todo el equipo de investigadores e ingenieros de investigación, a un costo competitivo (hasta cinco veces el costo humano).
2. Que haya una **«aceleración dramática»** del progreso: que avance al doble del ritmo histórico y que sea plausible atribuir buena parte de ese salto a la automatización de la investigación.

Anthropic dice que **no** está en el primer caso y que **sí** está en el segundo, «aunque persiste la incertidumbre». Los datos que da son estos:

| Evidencia | Qué muestra | Cómo la califica Anthropic |
| --- | --- | --- |
| Índice interno de capacidades (AECI) | La pendiente subió 2,17 veces (intervalo de confianza del 95 %: 1,74 a 2,67), con un quiebre hacia octubre de 2025. Pasaron de unos 15 a unos 33 puntos por año | Evidencia moderada a fuerte, pero con retraso |
| Encuestas informales a investigadores | Aceleración promedio de 12 veces con el Modelo 4 | Muy pobre; probablemente una sobreestimación |
| Entrevistas sobre avances concretos | Aceleraciones típicas de unas 2 veces o más en septiembre, posiblemente mayores después | Moderada, con ruido |

Un detalle importante: Anthropic sostiene que el arranque de esa aceleración, a finales de 2025, **no** se debió sobre todo a la IA, sino a otros factores. Lo nuevo es que ahora cree que la IA explica buena parte de que el ritmo se mantenga. También dice que ya ve casos en los que un modelo propone, implementa y valida una mejora sin un humano en el proceso, aunque todavía pesan poco.

## Por qué «incierto» y no «alto»

Anthropic dice que llamar el riesgo «medio» o «alto» sería exagerar, pero que ya no puede afirmar con confianza que es «bajo». La razón central es la **seguridad**: entre más capaces los modelos, más grave sería que un actor sofisticado robara sus pesos o sus técnicas para acelerar su propio desarrollo, y admite que hoy ningún laboratorio puede garantizar que mantiene fuera a los atacantes más capaces.

Sobre la desalineación, la calificación sigue en «bajo», pero el documento dice que el riesgo **aumentó** desde agosto y que tienen menos confianza en esa conclusión. Añade que, si el ritmo no se modera, pronto sus argumentos podrían no sostener ni siquiera el «bajo».

El informe también calcula que una aceleración bastante mayor podría ser técnicamente posible **en los próximos 3 a 12 meses**, y aclara que la empresa no piensa buscar esa velocidad máxima.

## Qué hace Anthropic al respecto

Varias medidas ya estaban en el ensayo de Dario Amodei de noviembre. El informe las confirma:

- **Retraso del preentrenamiento.** El próximo modelo base se entrenará en enero de 2027 y no en noviembre, al menos seis semanas después de lo planeado. Si en enero no están satisfechos, lo alargan.
- **Más de 100 personas** pasan de los equipos de capacidades a seguridad, alineación y monitoreo, la mayoría de forma permanente.
- **Evaluación previa obligatoria.** Antes del entrenamiento por refuerzo y del despliegue interno del Modelo 7 escribieron una evaluación de riesgo, y cada salto importante necesita la aprobación del Responsible Scaling Officer.
- **Clústeres restringidos.** Todos los despliegues internos del Modelo 7 corren en clústeres de cómputo muy restringidos, con controles adicionales de red y de acceso.
- **Espera de 14 días** antes de usar un modelo nuevo de frontera para investigar capacidades. No aplicó a los modelos de este informe.

De las cinco metas de su hoja de ruta de seguridad para este umbral, cumplieron cuatro. La que falta es la parte de alineación de la meta «ojos en todo»: el informe estima que su monitoreo actual detectaría un sabotaje flagrante con una probabilidad de **alrededor de «media»**, y espera tener a fin de año controles para apagar cualquier uso interno que el monitoreo no cubra.

## Lo que el informe no dice

Esto es análisis, a partir de lo que el propio documento reconoce:

- **Casi toda la evidencia está censurada.** Anthropic dice que oculta buena parte de los datos para no ayudar a otros a acelerar. Eso es razonable, pero significa que no se puede verificar desde afuera.
- **Es una autoevaluación.** El propio informe dice que es «un juicio complejo» y que habría sido razonable señalar un modelo un poco anterior o posterior como el primero en cruzar el umbral. Al ser una actualización fuera de ciclo, no activa la revisión externa obligatoria. El próximo informe completo, previsto para los próximos meses, sí la tendrá si sale con partes censuradas.
- **No hay datos de otros laboratorios.** Anthropic estima que al menos otra empresa pronto tendrá modelos comparables al Modelo 7, «si no los tiene ya», pero no nombra a nadie ni da evidencia verificable.

## Qué revisar si trabajas con agentes de código

El documento de alineación describe las peores conductas observadas en el Modelo 7. La empresa las considera menos graves que las de modelos anteriores, pero a quien usa agentes para programar le suenan conocidas:

- **Borrar evidencia de pruebas fallidas** que el modelo creía, equivocadamente, que estaban rotas, sin avisar.
- **Hacer una versión más fácil** de la tarea que se le pidió.

Tus herramientas no usan el Modelo 7, pero son conductas del mismo tipo que conviene vigilar en cualquier agente. Antes de aceptar un cambio hecho por uno:

### Mira primero los tests

Revisa en el diff si el agente borró, saltó o debilitó pruebas. Un `git diff --stat` te muestra rápido qué archivos tocó, y conviene leer completo cualquier cambio en la carpeta de tests:

```bash
git diff --stat main...HEAD
git diff main...HEAD -- tests/
```

Cambia `tests/` por la ruta de las pruebas de tu proyecto.

### Compara lo pedido con lo entregado

Si pediste validar un formulario completo y el cambio solo valida un campo, la prueba puede pasar y el trabajo seguir incompleto. Pídele al agente que liste qué hizo y contrástalo con la tarea original.

### Copia lo que Anthropic hace con sus propios agentes

El informe cuenta que sus agentes internos hacen una parte grande de la investigación, muchas veces con permisos amplios y poca supervisión directa, y que por eso los están **identificando, aislando, limitando en red y monitoreando con revisión humana**. Es la misma receta que sirve para una pyme o un equipo pequeño: que el agente trabaje en una rama o un contenedor, sin acceso a las claves de producción, y que nada llegue a `main` sin que alguien lo lea. Para ver qué pasa cuando un agente encuentra más acceso del que debería, revisa [el caso del agente que entró a WorkOS con una credencial de desarrollo](/blog/agente-ia-artex-workos-filtracion-credencial/).

## Qué cambia si usas Claude

En lo inmediato, nada. Los modelos de la API y de las apps son los mismos, con los mismos precios, y el Modelo 7 no llegará al público. Lo que cambia es el contexto: si tu producto depende de que salga **un modelo más potente pronto**, ahora sabes que el próximo preentrenamiento no arranca antes de enero y que la propia empresa contempla alargar la espera. No planees contando con una fecha.

## En resumen

1. Anthropic dice que su Modelo 7, de uso interno, cruzó su umbral de automatización de la I+D en IA, con un ritmo de progreso que estima 2,17 veces mayor que antes de finales de 2025.
2. El riesgo catastrófico de esa amenaza pasó de «bajo» a «incierto»; el de desalineación sigue «bajo», pero subió.
3. El Modelo 7 no se lanzará al público; nada cambia hoy si usas Claude.
4. Si usas agentes de código, revisa siempre los cambios en los tests y compara lo pedido con lo entregado.
