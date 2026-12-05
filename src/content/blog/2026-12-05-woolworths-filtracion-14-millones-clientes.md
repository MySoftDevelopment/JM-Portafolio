---
titulo: 'Filtración en Woolworths: una base de 14 millones de clientes expuesta y qué revisar en la tuya'
descripcion: 'Woolworths confirmó un acceso no autorizado a su base de unos 14 millones de clientes. Qué datos salieron y qué aprender si guardas datos de clientes.'
fecha: 2026-12-05
categoria: ciberataques
michi: antifaz
etiquetas: ['Woolworths', 'filtración de datos', 'Australia', 'programas de fidelización', 'phishing', 'MySQL', 'Laravel', 'Ley 1581']
formato: carrusel
resumen:
    - '**Woolworths**, el gigante australiano de supermercados, confirmó que delincuentes accedieron a su base de datos de clientes.'
    - 'La base tiene unos **14 millones** de registros. La empresa todavía no sabe cuántas personas están afectadas.'
    - 'Salieron nombres, fechas de nacimiento, direcciones, correos, teléfonos y números de la tarjeta de puntos. No tarjetas de crédito ni contraseñas.'
    - 'El riesgo principal es el **phishing**: mensajes falsos que usan tus datos reales para parecer legítimos.'
    - 'Si guardas datos de clientes, revisa qué columnas personales tienes y si de verdad las necesitas todas.'
fuentes:
    - titulo: 'Woolworths Group: Investigating cyber security incident (4 de diciembre de 2026)'
      url: 'https://www.woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/woolworths-group-cyber-incident.html'
    - titulo: 'Superintendencia de Industria y Comercio: Circular Externa sobre el Registro Nacional de Bases de Datos (Capítulo Segundo, Título V de la Circular Única)'
      url: 'https://sedeelectronica.sic.gov.co/sites/default/files/normatividad/CE_Implementacion_RNBD_fase_2.pdf'
    - titulo: 'ABC News: Woolworths data breach has the potential to be largest in Australian history (4 de diciembre de 2026)'
      url: 'https://www.abc.net.au/news/2026-12-04/woolworths-database-hacked-cyber-criminals/107463078'
    - titulo: 'BleepingComputer: Woolworths discloses data breach affecting up to 14 million Australians (4 de diciembre de 2026)'
      url: 'https://www.bleepingcomputer.com/news/security/woolworths-discloses-data-breach-affecting-14-million-australians/'
---

Woolworths Group, el grupo australiano de supermercados que según su propio sitio atiende a 24 millones de clientes cada semana, informó el viernes 4 de diciembre que identificó un **acceso no autorizado de delincuentes a su base de datos de clientes**. Esa base contiene alrededor de 14 millones de registros de clientes y miembros de su programa de puntos, Everyday Rewards.

Llega un día después de que contáramos [el hackeo a DoorDash](/blog/doordash-filtracion-datos-ataque-ia/), y el patrón se repite: no se llevaron tarjetas ni contraseñas, sino datos de contacto.

## Qué confirmó Woolworths

Esto es lo que dice el comunicado oficial y su sección de preguntas frecuentes:

- Detectó acceso no autorizado de «cyber criminals» a la base de datos de clientes del grupo.
- La base quedó contenida y **seguirá fuera de línea** hasta que termine la investigación.
- Contiene aproximadamente 14 millones de registros de miembros y clientes australianos. **Cuántas personas resultaron afectadas todavía se está evaluando.**
- Como precaución, restringió el acceso a la app y al sitio web de Everyday Rewards y tomó medidas para proteger los saldos de puntos.
- Notificó al Australian Cyber Security Centre y a la Oficina del Comisionado de Información de Australia (OAIC), el regulador de privacidad.
- Investiga con expertos internacionales en ciberseguridad y dice que va a notificar a todos los clientes.

Las compras en tiendas y en línea siguen funcionando, y se pueden seguir acumulando puntos. La excepción es Bank for Christmas, una opción para guardar las recompensas y gastarlas en Navidad: esos saldos no se pueden usar hasta que se restablezca el servicio, aunque la empresa dice que están seguros.

## Qué datos se expusieron

| Dato | ¿Expuesto? |
| --- | --- |
| Nombre y apellido | Sí |
| Fecha de nacimiento | Sí |
| Dirección | Sí |
| Correo y teléfono | Sí |
| Número de la tarjeta Everyday Rewards | Sí |
| Tarjetas de crédito y datos bancarios | No |
| Contraseñas | No |
| Documentos de identidad (licencia de conducción, pasaporte) | No |
| Clientes de Nueva Zelanda | No afectados |

## Lo que aún no se sabe

Woolworths no ha dicho cómo entraron los atacantes, cuándo descubrió el acceso ni quién está detrás. Lo que sigue viene de medios, no del comunicado:

- Según ABC News, la directora ejecutiva, Amanda Bardwell, pidió disculpas en rueda de prensa y dijo que hasta ese momento no habían recibido una demanda de rescate. Añadió que la empresa tiene la política de no pagar rescates.
- ABC también recuerda que a mediados de noviembre Woolworths pidió disculpas a clientes a quienes les vaciaron tarjetas de regalo sin explicación. No se ha establecido ninguna relación entre ese caso y esta filtración.
- Según BleepingComputer, el único incidente grande que el grupo había reconocido antes fue el de MyDeal, su marketplace, con 2,2 millones de clientes afectados hace unos cuatro años.

## Por qué 14 millones es una cifra grande

Ojo con leer la cifra como «14 millones de víctimas»: es el tamaño de la base, una persona puede tener más de un registro y la empresa aún no ha dicho cuántos afectados reales hay.

Según ABC, si se confirma la escala, sería una de las filtraciones más grandes de la historia del país:

| Incidente | Año | Personas o registros (según ABC) |
| --- | --- | --- |
| Latitude Financial | 2023 | Unos 14 millones |
| Woolworths | 2026 | Hasta unos 14 millones de registros (en evaluación) |
| MediSecure | 2024 | 12,9 millones |
| Optus | 2022 | 10 millones |

Según Woolworths, en este caso no salieron documentos de identidad, que son los que más sirven para suplantar a alguien ante un banco. Eso no hace inofensiva la filtración, como se ve abajo.

## Si eres cliente de Woolworths o de Everyday Rewards

Woolworths no opera en Colombia, pero si vives o viviste en Australia y usaste su programa de puntos, esto es lo que dice la empresa y lo que se desprende de ello:

1. **El riesgo principal es el phishing dirigido.** La propia empresa lo dice: correos, SMS o llamadas de delincuentes que se hacen pasar por Woolworths o Everyday Rewards.
2. **Un mensaje con tu nombre, tu dirección y tu fecha de nacimiento no prueba nada.** Esos datos ahora pueden estar en manos de quien te escribe.
3. **Woolworths nunca te va a pedir la contraseña ni datos bancarios** por llamada o mensaje, ni te va a pedir que hagas clic en un enlace para compartir datos.
4. **Si dudas, contacta a la empresa por sus canales oficiales**, no por el enlace o el número que trae el mensaje.
5. Aunque las contraseñas no se expusieron, si usas la misma en varios sitios, este es un buen momento para dejar de hacerlo.

## Qué aprender si guardas datos de clientes

Este análisis aterriza el caso en algo muy común aquí: una tienda en línea, un programa de puntos o un CRM hecho en Laravel con MySQL o MariaDB, en un VPS o en hosting compartido.

### 1. Haz el inventario de columnas personales

Lo primero es saber dónde están los datos personales. Esta consulta busca en el catálogo de MySQL o MariaDB las columnas cuyo nombre sugiere un dato personal. Cambia `tu_base` por el nombre de tu base de datos:

```sql
SELECT TABLE_NAME, COLUMN_NAME, DATA_TYPE
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'tu_base'
  AND COLUMN_NAME REGEXP 'email|correo|phone|telefono|celular|birth|nacimiento|address|direccion|documento|cedula'
ORDER BY TABLE_NAME;
```

Es una aproximación: solo encuentra columnas con nombres reconocibles. Revisa también tablas de logs, pedidos y copias viejas.

### 2. Pregúntate si cada dato hace falta

La base de Woolworths guardaba la fecha de nacimiento completa de millones de personas. Muchos programas de puntos la piden para un descuento de cumpleaños, que solo necesita día y mes. Cada columna que no guardas es una columna que nadie te puede robar. En Colombia, además, la Ley 1581 exige que el tratamiento tenga una finalidad informada al titular: si no puedes explicar para qué guardas un dato, probablemente no deberías tenerlo.

### 3. Que la app no muestre más de lo que necesita

En Laravel, la propiedad `$hidden` del modelo evita que campos como la fecha de nacimiento o el teléfono salgan en las respuestas JSON de la API por accidente. Para datos especialmente sensibles, el cast `encrypted` guarda el valor cifrado con la clave de la aplicación. Ninguna de las dos protege si roban también la clave o el servidor completo, pero sí reducen lo que se filtra cuando el problema está en un endpoint mal protegido o en un respaldo que quedó expuesto.

### 4. Separa y limita los accesos

Woolworths dice que el ataque tocó «la» base de datos de clientes. Si en tu caso el usuario de la base que usa la web es el mismo que usan los reportes, el panel administrativo y los scripts de exportación, cualquier fallo en uno abre todo. Usuarios de base de datos distintos, con permisos solo sobre las tablas que necesitan, limitan el daño.

### 5. Ten listo el plan para avisar

En Colombia, la Circular Única de la Superintendencia de Industria y Comercio establece que los incidentes de seguridad, incluido el acceso no autorizado a una base de datos, se reportan al Registro Nacional de Bases de Datos **dentro de los 15 días hábiles** siguientes a que se detectan y llegan a la persona o área encargada de atenderlos. Woolworths, al anunciar el incidente, ya había avisado a los reguladores y dijo qué datos salieron y cuáles no. Para una pyme sin equipo de sistemas, saber de antemano quién hace ese reporte y quién redacta el aviso a los clientes ahorra días cuando más importan.

## La lección

Con DoorDash ayer y Woolworths hoy, el botín de los atacantes no fueron tarjetas ni contraseñas, sino datos de contacto. Esos datos parecen menos graves, pero son exactamente lo que necesita una estafa creíble, y suelen estar en las tablas que nadie considera sensibles. Si tu sistema guarda nombre, teléfono, dirección y fecha de nacimiento de miles de clientes, ya tienes algo que vale la pena robar.

## En resumen

1. Woolworths confirmó un acceso no autorizado a su base de clientes, con unos 14 millones de registros; aún no sabe cuántas personas están afectadas.
2. Salieron nombres, fechas de nacimiento, direcciones, correos, teléfonos y números de la tarjeta de puntos; no tarjetas, datos bancarios, contraseñas ni documentos.
3. No se sabe cómo entraron ni quién fue, y según la empresa no ha habido demanda de rescate.
4. Si eres cliente, desconfía de cualquier mensaje que use tus datos reales y contacta a la empresa solo por sus canales oficiales.
5. Si guardas datos de clientes, haz el inventario de columnas personales, elimina lo que no necesitas, limita los accesos y ten listo el reporte a la SIC.
