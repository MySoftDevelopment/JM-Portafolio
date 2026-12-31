---
titulo: 'Roban código de Gemini 4 Hydrogen y Carbon a Google: qué se sabe y qué deja para tus entornos de prueba'
descripcion: 'Un atacante usó una credencial de un empleado para copiar código de dos modelos Gemini desde un entorno de pruebas. Qué confirmó Google, qué calla y qué revisar.'
fecha: 2026-12-31
categoria: ciberataques
michi: chip
etiquetas: ['Google', 'Gemini', 'Gemini 4 Hydrogen', 'Gemini 4 Carbon', 'Alphabet', 'SEC', 'Credenciales', 'Google Cloud']
formato: reel
resumen:
    - 'Google confirmó que un atacante copió **código** de dos de sus modelos, Gemini 4 Hydrogen y Gemini 4 Carbon, el 24 y 25 de diciembre.'
    - 'Entró a un entorno de pruebas en la nube aprovechando una falla relacionada con la credencial de un empleado. Google ya cortó el acceso.'
    - 'Según Google, no tocaron datos de clientes, de usuarios ni de entrenamiento, y no hay señales de que alteraran los modelos.'
    - 'Google no dice si se llevaron los **pesos** del modelo, cuánto código salió ni quién fue. Lo investiga con las autoridades.'
    - 'Si usas la API de Gemini, Google no pide hacer nada. La lección es para tus propios entornos de prueba: tratarlos como producción.'
fuentes:
    - titulo: 'Alphabet Inc.: Formulario 8-K, Item 1.05 (presentado el 29 de diciembre de 2026)'
      url: 'https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000091/goog-20261224.htm'
    - titulo: 'Google: Unauthorized exfiltration from a testing environment (29 de diciembre de 2026)'
      url: 'https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/'
    - titulo: 'SEC: reglas de divulgación de incidentes de ciberseguridad para empresas públicas (comunicado 2023-139)'
      url: 'https://www.sec.gov/newsroom/press-releases/2023-139'
    - titulo: 'Stock Analysis: Google says attacker stole code from two Gemini AI models over Christmas (29 de diciembre de 2026)'
      url: 'https://stockanalysis.com/news/google-gemini-model-code-stolen-breach/'
    - titulo: 'Google Cloud Docs: List and get service account keys'
      url: 'https://docs.cloud.google.com/iam/docs/keys-list-get'
---

Mientras medio mundo estaba en Navidad, alguien entró a un entorno de pruebas de Google y se llevó copias de código de dos modelos Gemini. Alphabet lo reportó el martes 29 de diciembre en un formulario 8-K ante la SEC, el regulador bursátil de Estados Unidos, y el mismo día Google publicó un comunicado firmado por Heather Adkins, vicepresidenta de ingeniería de seguridad, y Chris Betz, director de seguridad de la información de Google Cloud.

La forma en que entraron, una credencial de un empleado en un entorno de pruebas, es de las que pasan en empresas de cualquier tamaño.

## Qué pasó

Esto es lo que confirman el 8-K y el comunicado de Google:

- La intrusión ocurrió el **24 y el 25 de diciembre de 2026**.
- El objetivo fue un **entorno de pruebas independiente en la nube** donde había modelos Gemini.
- El atacante aprovechó una vulnerabilidad relacionada con **la credencial de un empleado**. Ninguno de los dos documentos explica qué falla era ni cómo se obtuvo la credencial.
- Obtuvo **copias de código de versiones de Gemini 4 Hydrogen y Gemini 4 Carbon**, dos modelos que Google describe como ampliamente disponibles.
- Los equipos de seguridad de Google bloquearon el acceso.
- Google dice que no ve señales de que alteraran los modelos ni de participación de alguien de adentro, y que no hubo acceso no autorizado a datos de clientes, de usuarios ni de entrenamiento.
- Tampoco ve indicios de que el atacante llegara a otros modelos, incluidos los de próxima generación que no ha lanzado.
- Sus productos y operaciones siguen funcionando con normalidad, y la empresa trabaja con las autoridades para identificar al atacante.

Según Stock Analysis, la acción de Alphabet bajaba 1,4 % la mañana del 29 de diciembre. Es un dato del medio, no de Google.

### Qué son Hydrogen y Carbon

En el blog contamos el lanzamiento de [Gemini 4 Hydrogen](/blog/gemini-4-hydrogen-precio-api-migrar-flash/), el modelo rápido y barato de la familia, pensado para código y agentes. Carbon es el modelo de razonamiento profundo de la misma familia. Hace menos de dos semanas Google presentó [Gemini Helium](/blog/gemini-helium-precio-api-migrar-hydrogen/) como sucesor de Hydrogen, aunque en ese momento Hydrogen no tenía fecha de retiro en la API.

### Lo que no se sabe

| Pregunta | Estado al 31 de diciembre |
| --- | --- |
| Si se llevaron los pesos del modelo | Ni el 8-K ni el comunicado lo mencionan: hablan solo de «código» |
| Cuánto código se copió | No lo dicen |
| Cómo se comprometió la credencial | No lo dicen |
| Quién está detrás | No se ha identificado; hay investigación con las autoridades |
| Efecto en el negocio | El 8-K no da ninguna estimación |

La primera pregunta es la importante. Los pesos son los números que el modelo aprende en el entrenamiento: con ellos, en teoría, alguien podría correr el modelo por su cuenta. El código que lo rodea (cómo se sirve, cómo se configura, cómo se prueba) también tiene valor, pero no es lo mismo. Google eligió la palabra «código» en los dos documentos y no aclaró más. Mientras no lo haga, cualquier titular que diga que «robaron Gemini» va más allá de lo confirmado.

## Por qué Google tuvo que contarlo así

El formato del aviso dice algo por sí solo. Alphabet lo presentó bajo el Item 1.05 del 8-K, la sección para **incidentes de ciberseguridad materiales**, es decir, relevantes para los inversionistas. Las reglas de la SEC, vigentes desde 2023, obligan a las empresas que cotizan en bolsa a contar en ese formulario qué pasó, su alcance, cuándo ocurrió y su efecto significativo real o probable, en general dentro de los cuatro días hábiles siguientes a decidir que el incidente es material.

Eso explica por qué el aviso salió tan rápido, cinco días después de la intrusión, y por qué es tan corto. Es un contraste fuerte con el [caso de Mistral Vibe](/blog/mistral-vibe-intrusion-sandboxes-codigo-github/), donde los clientes recibieron un correo siete semanas después y nunca hubo aviso público.

## El contexto que da Google

El comunicado añade un párrafo que no está en el 8-K: Google dice que ha visto varios intentos de acceder, «destilar» o sacar código de modelos de IA, contra Google y contra otras empresas del sector. Destilar es entrenar un modelo propio con las respuestas de otro más capaz. Como defensa, menciona detección automatizada, un muestreo «anti-destilación», bloqueo rápido de cuentas y los controles de su marco de seguridad para IA (SAIF).

Esto es análisis: hasta ahora la amenaza más comentada contra los laboratorios era la destilación por la API, que solo necesita una cuenta y muchas consultas. Aquí el atacante fue directo a la infraestructura. Para quien construye sobre modelos de terceros no cambia nada en el día a día, pero sí muestra que el código de un modelo ya es un objetivo tan atractivo como una base de datos de clientes.

## Si usas la API de Gemini

Según Google, no hubo acceso a datos de clientes ni de usuarios, y los modelos no fueron alterados. Google no le pide a nadie que cambie claves ni que haga algo. Con lo publicado hasta hoy, no hay una acción concreta que tomar en tus proyectos por este incidente.

Si Google amplía la información (por ejemplo, si confirma que hubo pesos de por medio o que el acceso fue más allá de ese entorno), vale la pena volver a revisarlo.

## La lección para tus entornos de prueba

Esta sección es aporte propio a partir de los hechos anteriores.

Lo que falló en Google, hasta donde se sabe, fue una combinación muy común: un entorno «de pruebas», separado del resto, con activos reales adentro y una credencial de una persona que daba acceso a él. Pasa igual en un proyecto pequeño. El servidor de staging con una copia de la base de datos de producción, el proyecto de Google Cloud o AWS que se creó para «probar algo» y quedó con una llave de cuenta de servicio en el portátil de alguien, el `.env` de pruebas que en realidad tiene claves que sirven en producción.

Hace una semana contamos que, según Cloudflare, [los ataques automatizados con IA van por los sitios de staging y previews](/blog/cloudflare-ataques-ia-staging-proteger-sitio/). El caso de Google es la otra cara: aunque el entorno no esté expuesto a internet, basta con una credencial.

### 1. Haz el inventario de lo que hay en tus entornos de prueba

Pregúntate qué hay en cada entorno que no es producción: ¿datos reales de clientes? ¿claves que también sirven en producción? ¿código que no quieres que salga? Si la respuesta es sí, ese entorno merece la misma protección que producción, o hay que sacar eso de ahí.

### 2. Revisa las llaves de cuentas de servicio en Google Cloud

Si usas Google Cloud, las llaves descargadas de cuentas de servicio son credenciales que viven fuera de Google y no expiran solas. Para ver cuáles creó alguien de tu equipo en una cuenta de servicio, con su fecha de creación:

```bash
gcloud iam service-accounts keys list \
    --iam-account=NOMBRE@ID_PROYECTO.iam.gserviceaccount.com \
    --managed-by=user
```

La salida muestra el `KEY_ID`, cuándo se creó (`CREATED_AT`) y cuándo vence (`EXPIRES_AT`). Una llave de hace años que nadie sabe dónde está es una buena candidata para borrarse. Según la documentación de Google Cloud, también pueden aparecer llaves que Google crea para su propio uso; con `--managed-by=user` ves solo las que creó alguien.

### 3. Ninguna credencial personal debería abrirlo todo

Una credencial de un empleado bastó para llegar a código de dos modelos. En tu equipo: que cada persona tenga solo los permisos que usa, que la verificación en dos pasos sea obligatoria en la nube y en GitHub, y que cuando alguien sale del proyecto se le quiten los accesos ese mismo día.

### 4. Ten claro cómo te vas a enterar

Google detectó el acceso y lo bloqueó. En una pyme sin equipo de sistemas, una intrusión el 24 de diciembre puede pasar inadvertida hasta enero. Activar alertas básicas de inicio de sesión y de creación de credenciales en tu proveedor de nube cuesta poco y cambia mucho el tiempo de reacción.

## En resumen

1. Un atacante entró el 24 y 25 de diciembre a un entorno de pruebas de Google aprovechando una falla relacionada con la credencial de un empleado.
2. Copió código de versiones de Gemini 4 Hydrogen y Gemini 4 Carbon. Google dice que no hubo acceso a datos de clientes, usuarios ni entrenamiento, ni alteración de modelos.
3. Ni el 8-K ni el comunicado dicen si salieron los pesos, cuánto código se llevaron ni quién fue.
4. Si usas la API de Gemini, Google no pide ninguna acción.
5. Para tus proyectos: trata los entornos de prueba como producción, revisa las llaves de cuentas de servicio y limita lo que abre cada credencial personal.
