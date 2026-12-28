---
titulo: 'Claude Desktop tenía un chequeo oculto que inspeccionaba tu PC: Anthropic dice que era una prueba y lo apagó'
descripcion: 'Investigadores hallaron en Claude Desktop un módulo cifrado que revisaba más de cien datos del equipo. Anthropic dice que buscaba revendedores y lo desactivó.'
fecha: 2026-12-28
categoria: ia
michi: lupa
etiquetas: ['Anthropic', 'Claude', 'Claude Desktop', 'Claude Code', 'Privacidad', 'Telemetría']
formato: reel
resumen:
    - 'Investigadores encontraron en Claude Desktop para Windows un módulo cifrado que revisaba **más de cien datos** del computador.'
    - 'Miraba hardware, red, antivirus, máquinas virtuales y hasta cuántas teclas y clics hacías en cinco segundos, sin leer qué escribías.'
    - 'Anthropic dice que era una prueba en algunas cuentas para atrapar **revendedores** de Claude, que no leía chats y que ya la apagó.'
    - 'No ha dicho cuántas cuentas probó ni qué datos guardó. El usuario no tenía forma de verlo ni de desactivarlo.'
    - 'Si usas [Claude Code](cloud code), puedes apagar la telemetría con variables de entorno. Y si compraste acceso a un revendedor, eso va contra las reglas de Anthropic.'
fuentes:
    - titulo: 'Addy Osmani (Anthropic) en X: respuesta sobre la prueba en Claude Desktop (27 de diciembre de 2026)'
      url: 'https://x.com/addyosmani/status/2137276318526148657'
    - titulo: 'LiteLoaderCC: claude-risk-control-report, análisis no oficial del módulo de Claude Desktop'
      url: 'https://github.com/LiteLoaderCC/claude-risk-control-report'
    - titulo: 'Claude Code Docs: Data usage (telemetría y cómo desactivarla)'
      url: 'https://code.claude.com/docs/en/data-usage'
    - titulo: 'Anthropic: Consumer Terms of Service'
      url: 'https://www.anthropic.com/legal/consumer-terms'
    - titulo: 'The Register: Anthropic Claude Desktop spyware allegation (20 de abril de 2026)'
      url: 'https://www.theregister.com/2026/04/20/anthropic_claude_desktop_spyware_allegation/'
---

El 27 de diciembre un ingeniero de Anthropic confirmó en X algo que venía circulando entre desarrolladores: la aplicación de escritorio de Claude traía un módulo cifrado, controlado desde los servidores de la empresa, capaz de inspeccionar a fondo el computador del usuario. Según Anthropic, era una prueba para detectar granjas de cuentas y revendedores, no leía conversaciones y ya está apagada.

La explicación no calmó a todo el mundo. La publicación superó los tres millones de vistas y recibió una nota de la comunidad que llama al módulo, sin rodeos, *spyware*. Para quien trabaja con Claude todos los días, la pregunta útil es otra: qué recogía exactamente, qué sigue enviando la aplicación y qué puedes controlar tú.

## Qué se encontró

El hallazgo viene de LiteLoaderCC, un proyecto no oficial que modifica la aplicación de escritorio de Claude y que, vale la pena decirlo, ofrece un complemento para evadir justamente este tipo de chequeos. Su informe es detallado y reproducible, pero no es una fuente neutral. Los datos de esta sección son suyos, no de Anthropic.

Según el informe:

- El componente se llama **umber-finch** y viaja cifrado dentro de la aplicación. Solo se ejecuta cuando el servidor lo pide: al iniciar sesión, la aplicación consulta un servicio de Anthropic que responde con un reto, una lista de **26 chequeos** y un permiso que contiene la clave para descifrar el módulo.
- Corre solo con inicio de sesión directo en Claude, cuando un interruptor remoto está activo y la organización lo permite.
- Los investigadores capturaron ese flujo en Claude Desktop para Windows el 25 de diciembre. En macOS solo hicieron análisis estático: el código existe, pero no confirmaron que se ejecute.
- En una prueba fuera de línea, el módulo hizo **153 consultas** al sistema y armó un informe de **136 campos**.
- El usuario no tiene ningún interruptor para verlo o apagarlo.

### Qué miraba

Las categorías que documenta el informe:

| Tipo | Ejemplos |
| --- | --- |
| Hardware y sistema | Versión de Windows, procesador, memoria, tarjeta gráfica, BIOS, discos, pantallas, claves del TPM, identificadores de la máquina |
| Estado del equipo | Tiempo encendido, si eres administrador, sesiones de escritorio remoto, procesos, variables de entorno, nombres de usuario |
| Seguridad | Secure Boot, Windows Defender, BitLocker, activación de Windows, modo de desarrollador |
| Entorno | Señales de máquina virtual o nube, herramientas de inyección como Frida, cambios en el archivo hosts, proxies, puertos abiertos, DNS |
| Actividad | Cuántos eventos de teclado y mouse hubo en la ventana durante cinco segundos |

Sobre ese último punto, el informe aclara que contaba eventos, no qué teclas oprimías ni dónde estaba el cursor. También dice que el módulo no leía las conversaciones, lo mismo que afirma Anthropic.

## Qué dijo Anthropic

La única respuesta pública hasta ahora es la de Addy Osmani, que trabaja en Claude Code en Anthropic. En resumen, dijo que:

- Fue una prueba en **algunas** cuentas de Claude Desktop para atrapar granjas de cuentas y a quienes revenden acceso a Claude, algo que prohíben sus políticas.
- El módulo no leyó los chats.
- La prueba ya está apagada.
- Si deciden incorporarlo a sus medidas contra el abuso, explicarán cómo funciona.

Lo que la respuesta no dice: cuántas cuentas participaron, desde cuándo, qué datos llegaron a los servidores, cuánto tiempo se guardan y si se pueden borrar. Tampoco hay un comunicado oficial ni una entrada en la documentación.

El motivo que da la empresa tiene respaldo en sus propias reglas. Los términos para usuarios individuales prohíben compartir las credenciales de la cuenta, ponerla a disposición de otra persona y revender los servicios. Detectar granjas de cuentas es un problema real. El reclamo de fondo no es el objetivo, sino el método: un chequeo profundo del equipo, sin aviso visible y sin forma de rechazarlo.

## No es la primera vez

En abril de 2026, el consultor de privacidad Alexander Hanff denunció que Claude Desktop para macOS instalaba sin avisar un manifiesto de Native Messaging, `com.anthropic.claude_browser_extension.json`, que autorizaba de antemano tres extensiones de Chrome a ejecutar un programa fuera del sandbox del navegador, incluso si el usuario nunca las había instalado. Según The Register, Anthropic no respondió entonces a la solicitud de comentarios.

Son casos distintos: aquel era una puerta preparada para una función del producto y este es un sistema antifraude. Lo que comparten es el patrón: la aplicación hace en el equipo algo que el usuario no ve, y alguien de afuera lo descubre primero. Para una empresa que hace de la seguridad parte central de su discurso, ese patrón pesa más que cada caso por separado.

## Qué sigue enviando Claude Code y cómo controlarlo

El mismo informe revisó la herramienta de terminal. En una captura de Claude Code 2.1.358, el arranque sin interfaz envió **102 eventos** de telemetría. Los investigadores dicen que no vieron el texto de los prompts ni de los comandos en esos eventos, y que el identificador del dispositivo es un valor generado localmente que se guarda en `~/.claude.json`.

La documentación oficial de Anthropic separa dos tipos de envío y da una variable para apagar cada uno:

- **Métricas** de uso, latencia y confiabilidad. Según Anthropic, nunca incluyen código, prompts ni rutas de archivos. Se apagan con `DISABLE_TELEMETRY=1`.
- **Reportes de errores**, con trazas internas de la herramienta. Antes de salir, oculta los patrones conocidos de secretos, rutas y datos personales. Se apagan con `DISABLE_ERROR_REPORTING=1`.
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` apaga todo el tráfico no esencial de una vez.

Para dejarlo fijo en tu usuario, agrega la clave `env` en `~/.claude/settings.json`:

```json
{
    "env": {
        "DISABLE_TELEMETRY": "1",
        "DISABLE_ERROR_REPORTING": "1"
    }
}
```

O, solo para la sesión actual de la terminal:

```bash
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
claude
```

Dos advertencias. La primera la da la propia documentación: apagar la telemetría también apaga la evaluación de *feature flags*, y eso puede dejar sin funcionar Control Remoto. La segunda viene del informe: estas variables no tocan el contexto que viaja con cada solicitud al modelo, como el directorio de trabajo y datos de Git. Eso tiene sentido, porque el modelo lo necesita para trabajar, pero conviene tenerlo claro antes de abrir Claude Code dentro de un repositorio con nombres o rutas que no quieras compartir.

Si usas Claude Code a través de Amazon Bedrock, Google Cloud o Microsoft Foundry, la documentación indica que las métricas y los reportes de errores vienen apagados por defecto.

## Qué significa para ti

Esto es análisis a partir de los hechos anteriores.

- **Si compraste acceso a Claude a un tercero.** Una cuenta compartida o un plan revendido puede parecer buena idea para pagar en pesos y no en dólares, pero es exactamente lo que esta prueba buscaba detectar y lo que prohíben los términos. Además del riesgo de bloqueo, esa cuenta la controla otra persona, que puede ver tus conversaciones y los archivos que subas. Si la usas para trabajo de clientes, el riesgo es tuyo y de ellos.
- **Si eres usuario normal con tu propia cuenta.** Según Anthropic, la prueba no leía chats y ya está apagada. No hay nada que reinstalar ni borrar. Lo razonable es estar atento a si la empresa publica la explicación que prometió.
- **Si administras equipos en una empresa.** Este caso es un buen motivo para revisar qué aplicaciones de IA tienen instaladas los empleados y con qué cuentas. Los planes empresariales dan a los administradores controles de telemetría que una cuenta personal no tiene. Y si tu política exige saber qué datos del equipo salen hacia terceros, «no lo sabemos» no es una respuesta aceptable para ningún proveedor.

## En resumen

1. Investigadores independientes, con un proyecto que vende evasión de estos chequeos, hallaron en Claude Desktop para Windows un módulo cifrado que revisaba hardware, red, seguridad y actividad del equipo.
2. Anthropic dice que era una prueba en algunas cuentas para atrapar revendedores, que no leía chats y que ya la apagó.
3. Falta saber cuántas cuentas se probaron, qué datos llegaron a sus servidores y cuánto tiempo se guardan.
4. En Claude Code puedes apagar métricas y reportes de errores con `DISABLE_TELEMETRY`, `DISABLE_ERROR_REPORTING` o `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`.
5. Si tu acceso a Claude viene de un revendedor, estás justo en el grupo que esta prueba buscaba, y tus conversaciones quedan en una cuenta que controla otra persona.
