---
titulo: 'Anthropic prohíbe usar Claude para romper criptografía y el NYT apunta a las curvas elípticas: qué cambia'
descripcion: 'Anthropic cambió su política de uso para impedir que Claude ayude a romper criptografía. Qué queda prohibido, qué sigue permitido y qué se sabe de la falla.'
fecha: 2026-12-09
categoria: ia
michi: megafono
etiquetas: ['Anthropic', 'Claude', 'OpenAI', 'Criptografía', 'Curvas elípticas', 'Política de uso', 'Criptografía poscuántica']
formato: carrusel
resumen:
    - 'Desde el 8 de diciembre, la política de uso de Anthropic **prohíbe usar Claude** para crear métodos nuevos o mejores de romper criptografía de uso amplio.'
    - 'Los filtros ya están activos en [Opus 5.5](opus cinco punto cinco), Fable 5.2 y Mythos 5.2, y aplican a todos los clientes, incluido el programa de verificación de ciberseguridad.'
    - 'Sigue permitido cifrar tu app, buscar bugs en código criptográfico y cambiar suites de cifrado viejas o semillas aleatorias débiles.'
    - 'Según **The New York Times**, la debilidad que encontraron Anthropic y OpenAI está en la criptografía de curvas elípticas. Ninguna empresa lo ha confirmado.'
    - 'El gobierno de Estados Unidos dice que no es una amenaza inmediata y generalizada. Lo práctico: haz inventario de dónde usas curvas elípticas y activa el intercambio híbrido poscuántico.'
fuentes:
    - titulo: 'Claude Changelog: Updates to our Usage Policy and cyber safeguards for cryptanalysis (8 de diciembre de 2026)'
      url: 'https://claude.com/changelog/cyber-safeguards-cryptanalysis'
    - titulo: 'Anthropic: Usage Policy, sección «Do Not Develop Cryptographic Attacks» (vigente desde el 8 de diciembre de 2026)'
      url: 'https://www.anthropic.com/legal/aup'
    - titulo: 'Anthropic y OpenAI: Joint statement on recent advances in cryptography (5 de diciembre de 2026)'
      url: 'https://www.anthropic.com/news/joint-statement-cryptography'
    - titulo: 'ONCD, NSA y CISA: Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (2 de diciembre de 2026)'
      url: 'https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf'
    - titulo: 'Microsoft, Brad Smith: AI safety can''t wait (8 de diciembre de 2026)'
      url: 'https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/'
    - titulo: 'BleepingComputer: Anthropic blocks AI-assisted cryptanalysis amid fears of ECC weakness (8 de diciembre de 2026)'
      url: 'https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/'
    - titulo: 'TechCrunch: Anthropic bans use of Claude to research vulnerabilities in widely used encryption (8 de diciembre de 2026)'
      url: 'https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/'
---

Anthropic cambió el 8 de diciembre su política de uso: desde ese día **está prohibido usar Claude para desarrollar métodos nuevos o mejorados de romper criptografía de uso amplio**, o para resolver los problemas matemáticos en los que se apoya su seguridad. No es solo una regla escrita: la empresa activó filtros en sus modelos que bloquean ese tipo de trabajo.

El cambio llega en una semana cargada. El 2 de diciembre el gobierno de Estados Unidos dijo que empresas de IA le habían reportado descubrimientos que afectan parte de la criptografía en uso; el 3, Chrome anunció que dejará de confiar en autoridades de certificación con claves P-256 (lo contamos en [esta entrada](/blog/chrome-p256-certificados-ssl-15-marzo-2027/)), y el 5, Anthropic y OpenAI confirmaron que fueron ellas. Lo nuevo del lunes es doble: la restricción de Anthropic y un reporte de The New York Times que, por primera vez, le pone nombre al tipo de criptografía afectada.

## Qué anunció Anthropic

Según la nota del registro de cambios de Claude y el texto de la política de uso:

- La política tiene una sección nueva, «Do Not Develop Cryptographic Attacks», vigente desde el 8 de diciembre de 2026. Prohíbe usar los productos de Anthropic para crear métodos nuevos o mejorados de romper criptografía de uso amplio en sistemas reales, **incluidos los esquemas antiguos o en desuso**, y para crear técnicas nuevas o mejores de resolver los problemas matemáticos en los que esa criptografía basa su seguridad.
- Los filtros ampliados ya funcionan en **Claude Opus 5.5, Fable 5.2 y Mythos 5.2**. Anthropic calcula que afectarán a menos del 0,006 % de las sesiones en Opus.
- Cubren la investigación que busca romper algoritmos estándar de hoy, sus reemplazos poscuánticos o el diseño de protocolos de comunicación seguros.
- Aplican a **todos los clientes**, también a los del Cyber Verification Program, el programa con el que Anthropic da acceso ampliado a investigadores de seguridad. Para esto no hay excepción.
- Las solicitudes bloqueadas aparecerán pronto bajo una categoría llamada «cryptanalysis».

La política también deja claro lo que **no** prohíbe: aprender, enseñar o explicar trabajos ya publicados, usar o implementar criptografía, diseñar esquemas nuevos y la investigación matemática sin relación, siempre que no se usen para lo prohibido. El registro de cambios agrega ejemplos concretos de lo que sigue permitido: cifrar datos en una app, buscar bugs en código criptográfico, cambiar suites de cifrado desactualizadas o semillas aleatorias débiles y poner el código al día con las buenas prácticas.

Hay un matiz que conviene notar. La política permite diseñar criptografía nueva, pero Anthropic advierte que **los filtros sí pueden bloquearla por error**, igual que parte de la investigación en teoría de números y complejidad computacional. Dice que los irá ajustando y que los falsos positivos se reportan con `/feedback` en Claude Code.

## Qué dice el reporte del New York Times

Ni Anthropic ni OpenAI han dicho qué algoritmos encontraron débiles. En su comunicado conjunto del 5 de diciembre explican que las fallas están en la matemática de fondo, no en bugs de software; que no afectan a los estándares poscuánticos de NIST; que no son una amenaza inmediata para el público; que restringieron el acceso a los hallazgos y que no publicarán los métodos ni la cronología exacta. También aclaran que no tienen que ver con los artículos recientes de Anthropic sobre criptografía de retículos.

Lo que sigue **no está confirmado por las empresas**. Según The New York Times, citado por BleepingComputer, TechCrunch y The Block:

| Dato | Según el reporte |
| --- | --- |
| Qué se rompe | Un ataque matemático contra la criptografía de curvas elípticas (ECC) |
| Quién lo encontró | Anthropic, en octubre |
| Quién lo reprodujo | OpenAI, en buena parte, en noviembre |
| ¿Hace falta un computador cuántico? | Algunas fuentes dicen que no |
| Alcance | Una fuente dice que solo afectaría una versión más débil del estándar |
| Curva afectada | No se ha dicho |

Nadie ha dicho cuánto cómputo hace falta ni qué tan grave es. Tampoco se sabe si afecta a secp256k1, la curva de las firmas de Bitcoin, ni a P-256. BleepingComputer recuerda que ni Google ni las empresas de IA han confirmado que el bloqueo de P-256 en Chrome tenga relación con el hallazgo.

## Qué dijeron el gobierno y Microsoft

La declaración conjunta de la Oficina del Director Nacional de Ciberseguridad (ONCD), la NSA y CISA del 2 de diciembre dice que, tras consultar con las empresas, su evaluación es que los avances recientes **«no representan una amenaza inmediata y generalizada»** para esa criptografía, pero pide a la industria y al gobierno actualizar la infraestructura digital con rapidez. Se apoya en la Orden Ejecutiva 14412, firmada en junio para acelerar la transición a la criptografía poscuántica.

El mismo lunes, Brad Smith, presidente de Microsoft, publicó una propuesta de regulación de IA que incluye **límites claros a que particulares desplieguen aplicaciones de IA diseñadas para romper cifrado**. No da umbrales ni mecanismos concretos.

## Qué cambia si usas Claude para programar

Esto es análisis, pensado para el stack de siempre: Laravel, Node.js, React, un VPS con Nginx.

- **Casi nada en el día a día.** Configurar HTTPS en Nginx, cifrar columnas en Laravel, firmar y verificar JWT, generar claves con OpenSSL, revisar que tu app no use una suite vieja o un `Math.random()` para tokens: todo eso entra en lo que el registro de cambios dice que sigue permitido.
- **Auditorías de código criptográfico, sí.** Pedirle a Claude que encuentre por qué tu verificación de firmas acepta tokens mal formados es buscar un bug en una implementación, no un ataque nuevo a un algoritmo.
- **Donde puede haber fricción:** si haces investigación académica en teoría de números, diseñas un protocolo propio o preparas retos de criptografía para un CTF que piden atacar un esquema conocido. Ahí el filtro puede saltar aunque tu trabajo sea legítimo. Si te pasa, repórtalo; no intentes reformular el pedido para esquivarlo, porque la política aplica al propósito, no a las palabras.

## Qué hacer mientras no se sepa qué curva es

No cambies todo a ciegas, pero sí averigua dónde dependes de curvas elípticas para moverte rápido si se nombra una.

### 1. Mira qué negocia tu servidor TLS

Desde cualquier equipo con OpenSSL 3.0, cambia `tudominio.com` por tu dominio:

```bash
openssl s_client -connect tudominio.com:443 -servername tudominio.com </dev/null 2>/dev/null \
  | grep -E 'Peer signature type|Server Temp Key|Server public key'
```

La salida se ve así:

```text
Peer signature type: ECDSA
Server Temp Key: X25519, 253 bits
Server public key is 256 bit
```

`Server Temp Key` es el intercambio de claves (aquí X25519, una curva elíptica) y `Peer signature type` con `Server public key` te dicen que el certificado usa ECDSA de 256 bits. Si ves eso, ya sabes que tu sitio depende de ECC en dos lugares.

### 2. Busca ECDSA en tu código

Los JWT firmados con `ES256`, `ES384` o `ES512` usan curvas elípticas. Desde la raíz del proyecto:

```bash
grep -rnE 'ES256|ES384|ES512|secp256|prime256v1' --exclude-dir=node_modules --exclude-dir=vendor .
```

Cada resultado es una pieza que cambiarías si su curva resultara afectada.

### 3. Activa el intercambio híbrido poscuántico

Es la medida que el gobierno, Chrome y Mozilla vienen pidiendo y no depende de saber qué curva cayó: el grupo `X25519MLKEM768` combina una curva con ML-KEM, y la conexión sigue segura mientras uno de los dos resista. La configuración para Nginx está en [la entrada sobre la NSA y la criptografía poscuántica](/blog/nsa-criptografia-poscuantica-anthropic-migrar-tls/).

## Criterio para decidir

- **Si tu cadena de certificados tiene una CA P-256:** eso ya tiene fecha, el 15 de marzo, y no depende de este reporte. Cámbiala ahora.
- **Si usas ECDSA en tu servidor o en tus JWT y todo lo demás está en orden:** no migres a ciegas. Termina el inventario y espera a que una fuente oficial nombre la curva. Si llega a ser la tuya, ya sabrás qué tocar.
- **Si manejas datos que deben seguir secretos por años** (historias clínicas, datos financieros, información cubierta por la Ley 1581): prioriza el intercambio híbrido poscuántico. El riesgo de que alguien guarde hoy el tráfico para descifrarlo después existe con o sin este hallazgo.
- **Si dependes de Claude para investigación criptográfica:** cuenta con bloqueos y busca otra vía para esa parte del trabajo. Anthropic no ha anunciado excepciones.

## En resumen

1. Desde el 8 de diciembre, la política de uso de Anthropic prohíbe usar Claude para crear ataques nuevos contra criptografía de uso amplio, y los filtros ya están activos en Opus 5.5, Fable 5.2 y Mythos 5.2.
2. Sigue permitido cifrar, implementar criptografía, buscar bugs en código criptográfico y corregir configuraciones débiles; la investigación matemática cercana puede chocar con falsos positivos.
3. Según The New York Times, la debilidad está en las curvas elípticas, pero Anthropic y OpenAI no lo han confirmado y nadie ha dicho qué curva es.
4. Haz inventario de dónde usas curvas elípticas (TLS y JWT), cambia ya cualquier CA P-256 y activa el intercambio híbrido `X25519MLKEM768`.
