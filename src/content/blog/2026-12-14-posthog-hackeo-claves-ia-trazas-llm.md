---
titulo: 'Hackeo a PostHog: robaron 329 claves de IA que estaban en texto plano dentro de prompts y trazas'
descripcion: 'Un atacante encadenó fallas de PostHog, de su servidor MCP a una inyección SQL, y se llevó 329 claves de IA. Qué pasó y cómo evitar secretos en tus trazas.'
fecha: 2026-12-14
categoria: ciberataques
michi: llave
etiquetas: ['PostHog', 'API keys', 'LLMjacking', 'MCP', 'Inyección SQL', 'Observabilidad', 'Agentes de IA']
formato: carrusel
resumen:
    - 'PostHog, una plataforma de analítica muy usada por equipos de software, confirmó que la atacaron entre el 6 y el 8 de diciembre.'
    - 'El atacante encadenó varias fallas: entró por su servidor [MCP](eme ce pe) y llegó a un endpoint viejo con **inyección SQL**.'
    - 'Se llevó **329 claves** de proveedores de IA que estaban en texto plano dentro de prompts, trazas y consultas.'
    - 'PostHog avisó a 760 personas con claves expuestas y a 2.365 administradores que deben cambiar las claves guardadas.'
    - 'La lección: nunca metas un secreto en un prompt, un evento o una traza. Si pasó, cambia esa clave hoy.'
fuentes:
    - titulo: 'PostHog: PostHog got attacked. Here’s what we’re doing about it (11 dic 2026)'
      url: 'https://posthog.com/blog/posthog-attack-dec-2026'
---

El 11 de diciembre PostHog, la plataforma de analítica de producto que muchos equipos usan para medir eventos y observar sus funciones de IA, publicó el informe de un ataque que sufrió entre el 6 y el 8 de diciembre. El atacante buscaba secretos y, según la empresa, sobre todo claves de proveedores de IA como OpenAI, Anthropic y Google. Se llevó 329.

Lo que hace distinto este caso no es el robo de claves, que ya es un patrón conocido. Es de dónde salieron: de prompts, conversaciones y trazas de modelos de lenguaje que llegaron a PostHog con la clave escrita en texto plano.

## Qué pasó, según PostHog

Según el informe, el atacante leyó el código abierto de PostHog para buscar fallas y logró encadenar varias, cada una abriendo la puerta a la siguiente. Esta es la cronología de la empresa (horas en UTC):

| Fecha y hora | Qué hizo el atacante | Cómo respondió PostHog |
| --- | --- | --- |
| 6 y 7 dic | Usó una falla del servidor MCP de PostHog para enviar peticiones a servicios internos y leer métricas y registros. | Bloqueó el acceso del MCP a sistemas internos el 8 dic a las 14:28. |
| 7 dic, 17:30 a 23:50 | Llegó a un endpoint interno obsoleto con una inyección SQL. Ejecutó 32 consultas contra la base de datos de EE. UU. y obtuvo acceso elevado. | Cerró el endpoint el 8 dic a las 13:53. |
| 7 y 8 dic | Aprovechó un error en la lógica de validación para subir el nivel de su cuenta y consultar el proyecto interno de PostHog. | Limitó el acceso elevado a correos de PostHog (8 dic, 13:16). |
| 7 y 8 dic | Se conectó a un servidor del almacén de datos, revisó 14 días de registros de consultas y las trazas internas de IA buscando secretos, y leyó la configuración y credenciales del servidor. | Bloqueó esos servidores desde internet y cambió sus contraseñas el 8 dic. |
| 8 dic, 05:56 | Última petición exitosa con sesión iniciada: una prueba para ver si sus credenciales seguían sirviendo. | |

Ese mismo 8 de diciembre PostHog cerró la sesión de todos los usuarios en EE. UU. y Europa, bloqueó las direcciones del atacante y revocó los tokens de aplicaciones conectadas. La empresa cuenta que detectó el ataque gracias a una herramienta de investigación de registros con IA.

## Qué se expuso

Lo confirmado por PostHog:

- **329 claves de proveedores de IA** sacadas de datos en texto plano.
- **Nombres y correos de 321 clientes**, que el atacante vio con el acceso elevado. La empresa dice que esos datos no incluían secretos.
- **Algunos secretos y ajustes internos** que considera de bajo riesgo y que igual rotó.

Lo que pudo quedar expuesto, aunque PostHog dice no tener evidencia de acceso: las sesiones y tokens de usuarios de EE. UU. del 7 de diciembre entre las 17:30 y las 23:50 (ya revocados), las claves de IA que los clientes guardaron cifradas en la configuración de AI Observability y secretos escritos en campos de destino, como un encabezado de webhook. Tampoco hay evidencia, según el informe, de que se descargaran eventos de analítica ni grabaciones de sesiones de clientes. En total, el incidente tocó a menos del 0,5 % de las organizaciones que usan PostHog.

Así se reparten las claves robadas por proveedor, según la tabla de la empresa:

| Proveedor | Claves |
| --- | --- |
| Google | 250 |
| OpenAI | 26 |
| Anthropic | 25 |
| Groq | 13 |
| OpenRouter | 12 |
| xAI | 3 |

PostHog dice que trabajó con cada proveedor para revocar esas claves. Además escribió a 760 personas cuyos proyectos mandaron una clave expuesta (con el proveedor y los últimos cuatro caracteres) y a 2.365 dueños y administradores de organizaciones con claves guardadas en AI Observability, que cada cliente debe cambiar porque PostHog no puede revocarlas.

## De dónde salieron las claves

El informe identifica tres orígenes, y los tres son errores fáciles de cometer:

1. **Clientes que pegaron su clave** en el asistente de configuración o en una consulta SQL.
2. **Los usuarios de los clientes.** Si tu producto deja que alguien escriba su propia clave en un chat y tú envías esa conversación como traza a PostHog, la clave de tu usuario queda guardada allí.
3. **Las funciones de IA de PostHog.** Al resumir trazas de un cliente, guardan ese trabajo en el proyecto interno de la empresa, con la clave incluida si la traza la traía.

El motivo, según PostHog, es el de siempre: con una clave ajena se puede usar un modelo y dejar que otro pague la cuenta. Es lo mismo que vimos en el [hackeo a Railway](/blog/railway-hackeo-claves-ia-variables-entorno/), donde las claves robadas generaron unos 740.000 dólares en consumo. La diferencia es que allí estaban en variables de entorno y aquí en datos que nadie pensaba como lugar de secretos.

## Qué revisar en tu proyecto

Esta sección es análisis a partir del informe; aplica uses PostHog u otra herramienta para observar prompts y respuestas.

### 1. Si PostHog te escribió

Sigue los pasos del correo: son específicos de tu cuenta. PostHog advierte que sus correos de seguridad solo salen de security@posthog.com y que nunca te pedirá una clave o una contraseña.

### 2. Aunque no te haya escrito

La empresa recomienda a todos revisar las claves personales de API en la configuración de la cuenta y borrar las que ya no usen, y quitar miembros y servicios conectados que sobren.

### 3. Mira qué secretos pasan por tus trazas

La regla que deja el caso es simple: un secreto no debe ir en un prompt, un evento ni una traza. Si alguna vez fue, hay que cambiarlo en el servicio al que pertenece. PostHog añade un detalle importante: si encuentras una clave que no reconoces, puede ser de uno de tus usuarios.

Un primer paso en un proyecto Laravel o Node es confirmar que tus claves solo se leen en un lugar, por ejemplo `config/services.php`, y que de ahí no terminan dentro de un mensaje o un evento:

```bash
grep -rnE "(OPENAI|ANTHROPIC|GEMINI|GOOGLE)_API_KEY" --include="*.php" --include="*.ts" --include="*.js" app/ config/ src/
```

Si la variable aparece en código que arma prompts o envía eventos, revisa esa ruta a mano.

### 4. Limpia el texto antes de enviarlo

Si tu producto deja que el usuario escriba libremente en un chat, no puedes controlar lo que pega. Lo razonable es filtrar antes de mandar la traza a cualquier herramienta externa. Un ejemplo en TypeScript que tapa cadenas largas con forma de token; ajusta el patrón a las claves que manejas y pruébalo con tus datos:

```ts
const PATRON_SECRETO = /\b[A-Za-z0-9][A-Za-z0-9_-]{31,}\b/g;

export function limpiarSecretos(texto: string): string {
    return texto.replace(PATRON_SECRETO, '[OCULTO]');
}
```

Puede tapar de más (identificadores largos, hashes), pero eso cuesta poco frente a guardar una clave. PostHog anunció que hará algo parecido de su lado antes de almacenar los eventos de IA.

### 5. Revisa tus propios puntos de entrada

La cadena del ataque deja tres lecciones:

- **El servidor MCP fue la primera puerta.** Si expones uno, que no pueda hablar con servicios internos que no necesita.
- **Un endpoint obsoleto seguía vivo.** Lo que nadie mantiene es buen lugar para una inyección SQL vieja. En Laravel, `php artisan route:list` te muestra todas las rutas registradas para revisar cuáles sobran.
- **Una credencial con permiso para todo.** El servicio comprometido podía leer todas las tablas; PostHog ahora dará a cada servicio una credencial limitada. En MySQL o MariaDB, eso es un usuario por servicio con `GRANT` solo sobre las tablas necesarias.

## Qué cambia para un equipo pequeño de aquí

También es análisis. Para un equipo en Colombia que paga la API de IA en dólares, el riesgo no termina en la variable de entorno. Si manda las conversaciones a una herramienta de observabilidad, cada mensaje viaja con lo que contenga: claves, contraseñas o datos personales. Si entre esos mensajes hay datos personales, también terminan copiados en el servicio de un tercero.

Vale la pena decidir de forma explícita qué se registra: quizá baste con métricas (tokens, latencia, errores) y una muestra filtrada del texto, en lugar del contenido completo de cada conversación.

## Resumen en pasos

1. PostHog confirmó que un atacante entró a sus sistemas internos entre el 6 y el 8 de diciembre encadenando fallas, del servidor MCP a una inyección SQL.
2. Se llevó 329 claves de proveedores de IA que estaban en texto plano en prompts, trazas y consultas, y vio nombres y correos de 321 clientes.
3. Si PostHog te escribió, sigue los pasos del correo y cambia las claves que te indique, incluidas las guardadas en AI Observability.
4. Revisa tus claves personales de API, miembros y servicios conectados, y desconfía de correos que te pidan secretos.
5. No envíes secretos en prompts, eventos ni trazas: filtra el texto antes de mandarlo y registra solo lo que necesitas.
