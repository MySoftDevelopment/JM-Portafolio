---
titulo: 'OpenAI dice que su IA refutó la conjetura de Poincaré en 4D: qué publicó y qué falta verificar'
descripcion: 'Un modelo interno de OpenAI firmó seis artículos que dicen refutar la conjetura suave de Poincaré en dimensión 4. Qué está comprobado en Lean y qué no.'
fecha: 2026-12-07
categoria: ia
michi: lupa
etiquetas: ['OpenAI', 'conjetura de Poincaré', 'esferas exóticas', 'Lean', 'matemáticas', 'verificación formal']
formato: carrusel
resumen:
    - 'El 4 de diciembre, OpenAI publicó seis artículos de un modelo interno que dicen refutar la **conjetura suave de Poincaré** en dimensión 4.'
    - 'Son 465 páginas en total. El artículo principal tiene 177 y aún no tiene revisión independiente publicada.'
    - 'Hay una prueba en [Lean](lin), pero sigue otro camino: no formaliza los argumentos de los seis artículos.'
    - 'No es el problema del milenio: ese era el caso de dimensión 3, y Perelman lo resolvió hace más de veinte años.'
    - 'La lección para quien programa: antes de creer un resultado de IA, mira **qué** se verificó y con qué herramienta.'
fuentes:
    - titulo: 'OpenAI (repositorio openai/math): historial de cambios, entrada del 4 de diciembre de 2026'
      url: 'https://github.com/openai/math/blob/main/history.md'
    - titulo: 'OpenAI (repositorio openai/math): alcance de la formalización en Lean de la familia 381'
      url: 'https://github.com/openai/math/blob/main/lean/docs/381.md'
    - titulo: 'OpenAI (repositorio openai/math): README, cómo se produjeron los resultados'
      url: 'https://github.com/openai/math/blob/main/README.md'
    - titulo: 'OpenAI: Exotic four-spheres detected by Khovanov homology (preprint, 4 de diciembre de 2026, PDF)'
      url: 'https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf'
    - titulo: 'OpenAI: The exact Yamabe invariant of an exotic four-sphere (preprint, 4 de diciembre de 2026, PDF)'
      url: 'https://github.com/openai/math/blob/main/preprints/The-exact-Yamabe-invariant-of-an-exotic-four-sphere-December-4-2026/paper.pdf'
    - titulo: 'OpenAI: teorema en Lean OAI.Geometry.SmoothPoincare'
      url: 'https://github.com/openai/math/blob/main/lean/OAI/Geometry/SmoothPoincare.lean'
    - titulo: 'OpenAI: instrucciones para verificar con Comparator'
      url: 'https://github.com/openai/math/blob/main/lean/ComparatorChallenges/README.md'
    - titulo: 'Clay Mathematics Institute: Poincaré Conjecture'
      url: 'https://www.claymath.org/millennium/poincare-conjecture/'
    - titulo: 'Wikipedia: Generalized Poincaré conjecture (contexto histórico)'
      url: 'https://en.wikipedia.org/wiki/Generalized_Poincar%C3%A9_conjecture'
---

El 4 de diciembre, OpenAI agregó a su repositorio público de matemáticas, `openai/math`, seis artículos con una afirmación enorme: la conjetura suave de Poincaré en dimensión 4 es falsa. Los artículos no tienen autores humanos. Según el propio repositorio, salen de un modelo interno de OpenAI que no se ha lanzado.

Hace apenas dos semanas contamos [la prueba de la hipótesis de Riemann hecha con Claude](/blog/hipotesis-riemann-demostracion-claude-lean/), que la comunidad de Lean certificó en un par de días. Este caso se parece en el titular, pero es muy distinto en lo que está comprobado.

## Qué publicó OpenAI

El historial del repositorio agrupa el anuncio como la «familia 381», titulada *Exotic four-spheres and the smooth Poincaré conjecture*. Son seis manuscritos con dos caminos distintos para llegar al mismo resultado: uno usa homología de Khovanov (una herramienta que viene de la teoría de nudos) y el otro, un conteo de monopolos no abelianos (ecuaciones de la física matemática).

| Manuscrito | Páginas |
| --- | --- |
| Exotic four-spheres detected by Khovanov homology | 177 |
| Gluing, sweep operators and skein width in dimension four | 90 |
| The exact Yamabe invariant of an exotic four-sphere | 61 |
| Polynomial monopole degrees and infinitely many exotic four-spheres | 57 |
| A smoothly knotted two-sphere with infinite cyclic knot group | 43 |
| The connected-sum monoid of smooth homotopy four-spheres | 37 |

En total son 465 páginas, contadas en los PDF publicados. El resumen del artículo principal arranca sin rodeos: «Refutamos la conjetura suave de Poincaré en dimensión cuatro». Otro de los artículos va más lejos y dice que hay infinitas versiones exóticas de la esfera de cuatro dimensiones, distintas entre sí.

Sobre el origen, el README explica que la gran mayoría de los resultados del repositorio salieron del mismo procedimiento: al modelo se le plantearon unos 4.000 problemas abiertos y cada resultado usó, en promedio, unas tres horas de cómputo de razonamiento de ChatGPT Pro. OpenAI describe estos textos como «datos de investigación en bruto», no como artículos pulidos, y advierte que los resultados sin formalizar «podrían tener problemas».

## Qué dice la conjetura, en corto

Piensa en la superficie de una pelota, llevada a cuatro dimensiones. La pregunta es si cualquier espacio que «se parece» a esa esfera desde la topología es también la misma esfera cuando se le exige ser suave, es decir, sin pliegues ni esquinas, de modo que se pueda hacer cálculo sobre él.

El contexto que ayuda a dimensionar la noticia:

- En dimensión 5 o más, quedó resuelta en los años sesenta, con el trabajo de Stephen Smale y otros.
- En dimensión 3, la resolvió Grigori Perelman en 2002 y 2003. Ese es el **problema del milenio**: el Instituto Clay lo marca como resuelto y le otorgó el premio en 2010, que Perelman rechazó.
- En dimensión 4, Michael Freedman probó en 1982 la versión topológica, y por eso ganó la medalla Fields en 1986. La versión **suave** quedó abierta.

Así que, si el resultado se confirma, no se gana un premio del milenio, pero sí se cierra una de las preguntas abiertas más conocidas de la topología. Una «esfera exótica» es justo el contraejemplo: un espacio que topológicamente es la esfera, pero que no se puede transformar suavemente en ella.

Uno de los artículos explica cómo distinguirlas con un dato concreto: el invariante de Yamabe, una medida relacionada con la curvatura. La esfera estándar tiene el valor máximo posible en dimensión 4, que es positivo. La esfera que construye el modelo tendría un valor negativo. Si el signo es distinto, no pueden ser la misma esfera suave.

## Qué está verificado en Lean y qué no

Aquí está la parte que los titulares no cuentan. OpenAI publicó una prueba en Lean, un lenguaje en el que cada paso de una demostración se escribe como código y un núcleo pequeño revisa que cada paso se siga de los anteriores. El teorema se llama `smooth_dimension_four_false` y su enunciado está adaptado del que ya existía en Mathlib, la biblioteca matemática de Lean. Eso es buena señal: no es un enunciado que OpenAI se haya inventado a la medida.

Pero la nota de alcance del propio OpenAI dice dos cosas que importan:

1. **La prueba en Lean es distinta de los argumentos de los artículos.** Usa la construcción del artículo sobre el invariante de Yamabe y un conteo de monopolos, pero descarta la equivalencia con la esfera estándar por otro camino.
2. **Solo formaliza la negación de la conjetura**, es decir, que existe al menos una esfera exótica. Las otras afirmaciones (infinitas esferas, el resultado con homología de Khovanov, el nudo de dimensión 2) quedan, por ahora, solo en papel.

El artículo de 177 páginas, el que encabeza el anuncio, no está formalizado. Y a diferencia del caso de Riemann, al cierre de esta entrada no encontramos un comunicado de Lean y Mathlib que certifique el resultado ni una revisión publicada por especialistas en topología de dimensión 4.

## El antecedente que el anuncio no menciona

El mismo historial de `openai/math` registra que el 7 de octubre OpenAI retiró tres manuscritos de su colección, entre ellos uno sobre la conjetura de Hodge para productos de superficies K3, porque un error de signo invalidaba un argumento central. Ese día también corrigió otros 14. Documentarlo así es un buen hábito, pero recuerda que un texto largo y convincente escrito por un modelo puede tener un hueco que nadie vio en una primera lectura.

## Cómo comprobarlo tú mismo

El repositorio trae las instrucciones para revisar sus pruebas con Comparator, una herramienta del proyecto Lean que compara el teorema demostrado con el enunciado del reto y verifica que solo se usen los axiomas permitidos. Para esta familia, el archivo de configuración permite únicamente los tres axiomas estándar de Lean: `propext`, `Quot.sound` y `Classical.choice`.

Según el README de los retos, primero instalas `comparator`, `landrun` y `lean4export` y los dejas en el `PATH`. Luego, desde la carpeta `lean/` del repositorio:

```bash
lake update
lake exe cache get
lake env comparator ComparatorChallenges/SmoothPoincare.json
```

Dos advertencias del propio repositorio: la biblioteca es muy grande y recomiendan compilar solo partes pequeñas, y en Linux la compilación completa puede fallar si el valor de `vm.max_map_count` es bajo. Y recuerda el límite: aunque el chequeo pase, solo confirma la existencia de una esfera exótica por la ruta de Lean, no las 465 páginas de argumentos.

## Qué significa para quien trabaja en tecnología

Esto es análisis, no parte del anuncio.

**Los modelos ya producen trabajo que hay que tomar en serio.** No hay un producto nuevo que puedas usar mañana: el modelo es interno. Pero que un sistema produzca 465 páginas en un área tan técnica y que al menos el enunciado central tenga una prueba formal que cualquiera puede revisar cambia la conversación sobre qué tareas le puedes delegar a una IA.

**Generar es barato, verificar es lo caro.** El caso de Riemann se aceptó rápido porque la verificación era completa, reproducible y la hicieron terceros. Aquí la verificación es parcial y, por ahora, la publicó el mismo autor. Esa misma diferencia aparece en tu trabajo diario cuando un asistente te entrega un cambio grande:

- **¿Qué se verificó?** Si las pruebas cubren un camino distinto al del código que vas a desplegar, no estás verificando ese código. Es exactamente lo que pasa con la prueba en Lean frente a los artículos.
- **¿Quién verificó?** Si el mismo agente escribió el código y las pruebas, falta un revisor independiente: tu CI con reglas que el agente no puede tocar, o una persona.
- **¿Qué quedó fuera?** Un resumen que dice «todo pasa» puede omitir la parte más larga y difícil. Revisa qué archivos no tienen pruebas.

**Cuándo creer el titular.** Si mañana lees «la IA demostró X», la pregunta útil no es si suena creíble, sino si hay una verificación formal del enunciado completo y si la revisó alguien distinto del autor. Con los datos de hoy, la respuesta en este caso es: parcialmente y todavía no.

## Resumen en pasos

1. El 4 de diciembre, OpenAI publicó seis artículos de un modelo interno que dicen refutar la conjetura suave de Poincaré en dimensión 4.
2. Son 465 páginas. El artículo principal, de 177, usa homología de Khovanov. Otro camino usa monopolos y el invariante de Yamabe.
3. La prueba en Lean demuestra que existe al menos una esfera exótica, pero por una ruta distinta de la de los artículos. El resto sigue sin formalizar.
4. No es el problema del milenio: ese era la dimensión 3, resuelta por Perelman. Aun así, sería un resultado importante si se confirma.
5. En octubre, OpenAI retiró tres manuscritos de la misma colección por un error de signo: falta revisión independiente.
6. Para tu trabajo: con código generado por IA, revisa qué se verificó, quién lo verificó y qué quedó por fuera.
