---
titulo: 'Anthropic envió los títulos de tus chats de Claude a Sift durante dos años y medio: qué salió y qué hacer'
descripcion: 'Desde junio de 2024, Claude en la web y en Desktop mandó títulos de chats, proyectos y artifacts a Sift, un proveedor antifraude. Qué se compartió y qué revisar.'
fecha: 2027-01-02
categoria: ia
michi: candado
etiquetas: ['Anthropic', 'Claude', 'Sift', 'Privacidad', 'Claude Code', 'Scripts de terceros']
formato: carrusel
resumen:
    - 'Anthropic admitió que Claude envió los **títulos** de chats, proyectos y artifacts a Sift, una empresa antifraude, desde junio de 2024 hasta diciembre de 2026.'
    - 'Los títulos a veces copian el prompt palabra por palabra. También salieron direcciones de página y, en la app móvil, la **ubicación** de quienes dieron el permiso.'
    - 'Afectó a Claude en la web y en Desktop en todos los planes. La API, Bedrock, Vertex AI y [Claude Code](cloud code) en la terminal quedaron por fuera.'
    - 'Lo descubrió un usuario revisando la caché de su Mac, días después del chequeo oculto de Claude Desktop. Anthropic pidió disculpas y audita a sus proveedores.'
    - 'Actualiza la app móvil a la [1.260709](uno punto doscientos sesenta mil setecientos nueve) o superior y reinicia Claude Desktop. Y revisa qué ven los **scripts de terceros** en tu app.'
fuentes:
    - titulo: 'Claude Help Center: Chat titles and location data erroneously shared with our fraud prevention provider'
      url: 'https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider'
    - titulo: 'Claude Help Center: Removing a fraud prevention test from Claude'
      url: 'https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude'
    - titulo: 'Rahul Patil (Anthropic) en la cuenta de X de Anthropic: disculpa y compromisos (31 de diciembre de 2026)'
      url: 'https://x.com/AnthropicAI/status/2138823724597948788'
    - titulo: 'David Bellamy en X: hallazgo del rastreador de Sift en Claude'
      url: 'https://x.com/DavidRBellamy/status/2138458339247833340'
    - titulo: 'DavidBellamy/claude-sift-beacon-evidence: archivos de caché y pasos para verificarlos'
      url: 'https://github.com/DavidBellamy/claude-sift-beacon-evidence'
    - titulo: 'Anthropic: Privacy Policy'
      url: 'https://www.anthropic.com/legal/privacy'
    - titulo: 'Función Pública: Ley 1581 de 2012 (protección de datos personales)'
      url: 'https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981'
    - titulo: 'Engadget: Anthropic says some Claude user data was unintentionally sent to a fraud detection vendor (1 de enero de 2027)'
      url: 'https://www.engadget.com/2361715/anthropic-claude-user-data-unintentionally-sent-to-a-fraud-detection-vendor/'
---

Pocos días después de apagar el chequeo oculto de Claude Desktop, del que hablamos en [esta entrada](/blog/claude-desktop-chequeo-oculto-pc-anthropic-prueba/), Anthropic publicó un segundo aviso de privacidad, y este es más largo en el tiempo. Durante dos años y medio, Claude en la web y en la aplicación de escritorio envió los títulos de las conversaciones, proyectos y artifacts de sus usuarios a **Sift**, una empresa que Anthropic contrata para detectar cuentas falsas y fraude.

La propia empresa lo resume en una frase de su centro de ayuda: Sift no necesitaba esos datos «y no debimos enviarlos».

## Qué se compartió

El aviso oficial, publicado la noche del 31 de diciembre (hora de Colombia), enumera tres tipos de datos:

- **Títulos de chats, proyectos y artifacts.** Casi siempre son resúmenes cortos que Claude genera solo, pero Anthropic reconoce que pueden citar el prompt palabra por palabra, y que el usuario también puede editarlos. No se enviaron las conversaciones completas. Según Anthropic, Sift le aseguró que no usa esos títulos para entrenar sus modelos.
- **Direcciones de página.** Si abriste Claude desde un enlace con un prompt ya escrito, ese prompt iba en la URL. En Claude Console, las direcciones podían incluir texto de búsqueda, filtros de uso o el inicio de un prompt de un enlace compartido del Playground. Las solicitudes y respuestas de la API no se compartieron.
- **Ubicación, en casos limitados.** Si le diste permiso de ubicación a la app móvil de Claude, Sift pudo recoger la ubicación del dispositivo en las versiones publicadas entre septiembre de 2025 y julio de 2026.

### Qué productos y en qué fechas

| Producto | Periodo en que se enviaron títulos |
| --- | --- |
| Claude en la web y Claude Desktop (todos los planes) | Junio de 2024 a diciembre de 2026 |
| Claude Code en la web | Enero a mayo de 2026 |
| Claude Code dentro de Claude Desktop | Enero a diciembre de 2026 |
| Claude Duet en la web y en Claude Desktop | Septiembre a diciembre de 2026 |

Quedaron por fuera la API de Claude, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, Claude Code en la terminal, Claude Desktop en modo de terceros y Claude for Government. Que diga «todos los planes» importa: en principio incluye Team y Enterprise, que sí se habían salvado del chequeo de Desktop.

Anthropic dice que sigue investigando, que actualizará la página si encuentra más envíos indebidos a Sift y que está auditando lo que comparte con el resto de sus proveedores.

## Cómo se supo

No fue una auditoría interna. Un día antes del aviso, el usuario David Bellamy publicó en X que había encontrado en la caché de Claude Desktop para Mac un rastreador de Sift servido desde un subdominio de Anthropic, `s-cdn.anthropic.com`. Según el repositorio donde dejó los archivos para que cualquiera los verifique:

- Ese subdominio apuntaba por DNS (un registro CNAME) a `b-0.hexagon-cdn.com`, y el certificado de la respuesta estaba a nombre de Sift Science.
- Cada envío llevaba el título de la página, que en Claude es el título del chat, la URL de la conversación, identificadores de cuenta y sesión, y unos 75 parámetros que describen el navegador y el equipo.
- El texto de los mensajes no iba en esos envíos.

El archivo más antiguo que muestra es de septiembre de 2026. Estos detalles son del hallazgo de Bellamy, no de Anthropic, aunque el aviso oficial confirma lo esencial: títulos y direcciones llegaron a Sift.

## La disculpa

La misma noche, Rahul Patil, quien dirige ingeniería en Anthropic, publicó una disculpa en la cuenta oficial de la empresa. Admitió que hubo dos incidentes de privacidad en una semana, que probablemente los usuarios se enteraron por otros antes que por Anthropic y que la empresa fue «demasiado lenta» en comunicarlo. Sus compromisos:

- Publicar principios de privacidad a los que los usuarios puedan exigirles cumplimiento.
- Auditar todas las relaciones con proveedores e informar lo que encuentren.
- Revisar su propia recolección de datos y quitar lo que no necesiten.
- Poner más personal e infraestructura en esta área.

El aviso sobre el chequeo de Desktop también se actualizó esa semana con datos que no había el 28 de diciembre: la prueba corrió del 15 al 27 de diciembre en menos del **10 %** de las cuentas Free, Pro, Max y Ultra que usaban la app, nunca en Team, Enterprise ni API, y Anthropic dice que está borrando lo recogido. La app móvil tenía código de una prueba parecida, que también está apagada.

## Qué hacer si usas Claude

Anthropic no pide cambiar contraseñas. Lo que sí pide:

1. En iPhone o Android, tener la app de Claude en la versión **1.260709** o superior.
2. En la web o en Claude Desktop, recargar las pestañas abiertas y reiniciar la aplicación.
3. Para quitar el código del chequeo de Desktop, actualizar a la versión **20.3155.2** o superior en el canal estable.

Si quieres saber qué datos tuyos tiene Anthropic, su política de privacidad indica que las solicitudes se hacen a `privacy@anthropic.com` y al delegado de protección de datos en `dpo@anthropic.com`. La política reconoce, según la ley que te aplique, el derecho a saber qué datos procesa y a qué categorías de terceros los entrega.

### Un ángulo desde Colombia

La Ley 1581 de 2012 le da al titular de los datos, entre otros, el derecho a ser informado, previa solicitud, del uso que se le ha dado a sus datos personales y a presentar quejas ante la Superintendencia de Industria y Comercio. Si la SIC tiene competencia sobre una empresa como Anthropic en este caso es una discusión jurídica que no nos corresponde resolver, pero pedir la información no cuesta nada y deja constancia.

Y una sugerencia de análisis, no un dato: si usaste Claude para algo sensible (salud, asuntos legales, datos de clientes), mira la lista de títulos en tu historial. Eso es, en la práctica, lo que salió.

## La lección para quien desarrolla: todo script de terceros ve tu título y tu URL

Este es el punto que más le sirve a quien construye aplicaciones web, y el aviso no lo dice. Por lo que muestra el hallazgo, no hizo falta un código especial para «mandar los títulos a Sift»: el script recogía el título y la dirección de cada página. Detrás hay tres decisiones que en cualquier proyecto parecen inofensivas:

- **Poner contenido del usuario en `<title>`.** Claude titula la pestaña con el nombre del chat. Cualquier script cargado en la página puede leer `document.title`, y uno de analítica o antifraude que registre el título de cada página se lo lleva.
- **Poner contenido del usuario en la URL.** Un prompt, una búsqueda o un filtro en la cadena de consulta viaja con cada solicitud que hace la página y queda en registros de terceros.
- **Servir el script externo desde un subdominio propio.** Con un CNAME, el rastreador parece de la casa. Eso esquiva bloqueadores y, peor, esconde al proveedor de quien revisa el tráfico.

### Cómo revisarlo en tu proyecto

En una app React, Laravel o con cualquier otro stack, tres revisiones rápidas:

```bash
# 1. ¿Dónde pones datos del usuario en el título de la pestaña?
grep -rn "document.title" src/
grep -rn "<title>" resources/views/

# 2. ¿A qué apunta cada subdominio que sirve scripts?
dig +short CNAME cdn.tudominio.com
```

Para la tercera, abre la pestaña Network de las herramientas de desarrollo del navegador, filtra por los dominios que no son tuyos y busca en los parámetros el título o la ruta de la página. Si aparece el nombre de un cliente, un número de pedido o una consulta médica, tienes el mismo problema que Anthropic.

Las salidas razonables: títulos genéricos en las vistas privadas (por ejemplo, «Conversación» en lugar del tema), identificadores opacos en la URL en vez de texto del usuario, y cargar los scripts de terceros solo en las páginas donde hacen falta, como el registro o el pago, no en toda la aplicación. Si tu sitio maneja datos personales de usuarios en Colombia, ese inventario de proveedores te sirve además para responder cuando alguien pida, como le permite la Ley 1581, que le informes qué uso se le ha dado a sus datos.

## En resumen

1. Anthropic reconoció que Claude envió a Sift los títulos de chats, proyectos y artifacts desde junio de 2024 hasta diciembre de 2026, en la web y en Desktop, en todos los planes.
2. También salieron direcciones de página con prompts o búsquedas y, en la app móvil, la ubicación de quienes dieron ese permiso.
3. La API, Bedrock, Vertex AI, Foundry y Claude Code en la terminal no se vieron afectados.
4. Actualiza la app móvil a la 1.260709 o superior, reinicia Claude Desktop y, si quieres saber qué datos tuyos salieron, escribe a privacy@anthropic.com.
5. Si desarrollas, revisa qué ponen tus vistas en el título y en la URL, y qué scripts de terceros pueden leerlo.
