---
titulo: 'Node.js corrige 17 vulnerabilidades, cuatro de severidad alta: actualiza a 22.24.0, 24.24.0 o 26.15.0'
descripcion: 'La actualización de diciembre de Node.js corrige 17 fallos: un cierre remoto en HTTP/2, saltos de autenticación TLS y un bloqueo con claves PEM. Qué versión instalar.'
fecha: 2026-12-09
categoria: seguridad
michi: escudo
etiquetas: ['Node.js', 'CVE-2026-143941', 'CVE-2026-143942', 'CVE-2026-143948', 'TLS', 'HTTP/2', 'mTLS']
formato: carrusel
resumen:
    - 'Node.js publicó el 9 de diciembre parches para **17 vulnerabilidades**: cuatro altas, doce medias y una baja.'
    - 'Las versiones corregidas son [22.24.0](veintidós punto veinticuatro), [24.24.0](veinticuatro punto veinticuatro) y [26.15.0](veintiséis punto quince). Node.js 20 o anterior no recibe parche.'
    - 'Lo más grave: un cliente sin cuenta puede **tumbar un servidor HTTP/2** que sirve archivos con respondWithFD.'
    - 'También hay fallos que dejan pasar certificados de cliente no válidos en TLS y una clave PEM manipulada que congela todo el proceso.'
    - 'Qué hacer hoy: revisa la versión con node -v en cada entorno, actualiza y **reinicia los procesos**.'
fuentes:
    - titulo: 'Node.js: Wednesday, December 9, 2026 Security Releases'
      url: 'https://nodejs.org/en/blog/vulnerability/december-2026-security-releases'
    - titulo: 'Node.js 22.24.0 (LTS): notas de la versión'
      url: 'https://nodejs.org/en/blog/release/v22.24.0'
    - titulo: 'Node.js 24.24.0 (LTS): notas de la versión'
      url: 'https://nodejs.org/en/blog/release/v24.24.0'
    - titulo: 'Node.js 26.15.0 (LTS): notas de la versión'
      url: 'https://nodejs.org/en/blog/release/v26.15.0'
    - titulo: 'Node.js Release: calendario de soporte (schedule.json)'
      url: 'https://github.com/nodejs/Release/blob/main/schedule.json'
---

El proyecto Node.js publicó este 9 de diciembre actualizaciones de seguridad para sus tres líneas con soporte. Corrigen **17 vulnerabilidades**: cuatro de severidad alta, doce media y una baja. Casi todas están en TLS y HTTP/2, y varias son arreglos incompletos de fallos que se corrigieron en las actualizaciones anteriores, entre ellas la de octubre que [contamos aquí](/blog/nodejs-seguridad-octubre-2026/).

El aviso oficial no menciona explotación activa y, al momento de escribir esto, ninguno de estos 17 CVE aparece en el catálogo de vulnerabilidades explotadas de CISA. Tampoco hay ejecución remota de código como en octubre. Pero hay un cierre remoto sin autenticación y varios saltos de autenticación, así que vale la pena actualizar esta semana.

| Línea | Estado | Versión corregida |
| --- | --- | --- |
| Node.js 26 (Lithium) | LTS activa | 26.15.0 |
| Node.js 24 (Krypton) | LTS en mantenimiento | 24.24.0 |
| Node.js 22 (Jod) | LTS en mantenimiento, soporte hasta el 30 de abril de 2027 | 22.24.0 |
| Node.js 20 o anterior | Sin soporte | Sin parche: el aviso recuerda que las versiones sin soporte siempre quedan afectadas |

Las tres versiones traen además OpenSSL 3.5.10, llhttp 9.5.0 y zstd 1.6.0, y una versión nueva de undici (el cliente HTTP que usa `fetch()`): 6.29.2 en la 22, 7.30.4 en la 24 y 8.14.1 en la 26. Ojo: el arreglo de CVE-2026-143947 viene marcado como cambio *semver-minor*, por eso el número de versión sube en el segundo dígito y no en el último.

## Las cuatro de severidad alta

Las cuatro afectan a las líneas 22, 24 y 26.

### CVE-2026-143941: un cliente puede tumbar un servidor HTTP/2

Si tu servidor HTTP/2 entrega archivos con `stream.respondWithFD()`, un cliente remoto y sin autenticar puede cancelar el *stream* (con un `RST_STREAM`) mientras la lectura del archivo está en curso. El recolector de basura libera un objeto que libuv todavía usa y, cuando la lectura termina, **el proceso se cae con un fallo de segmentación**. Según el aviso, funciona con TLS y sin TLS, con la configuración por defecto.

### CVE-2026-143942: un certificado de cliente no válido queda como autorizado

En un servidor TLS con `requestCert`, una `ca` y `rejectUnauthorized: false`, que decide quién es el usuario mirando `socket.authorized` y la identidad del certificado, un cliente puede conectarse con un certificado legítimo y luego **renegociar** (TLS 1.2) con otro emitido por una CA que no es de confianza. `authorized` se queda en `true`, y el cliente puede hacerse pasar por otro usuario.

### CVE-2026-143943: IPv6 entre corchetes salta la verificación del certificado

Es un arreglo incompleto de CVE-2026-106072, uno de los fallos de octubre. `tls.checkServerIdentity()` no reconoce `[::1]` (justo lo que devuelve `new URL().hostname` para una IPv6) como dirección IP, así que lo compara con los nombres DNS del certificado. El aviso aclara que importa sobre todo con **CA privadas o internas**, donde alguien puede conseguir un certificado con ese nombre.

### CVE-2026-143948: una clave PEM congela el proceso

Si tu aplicación recibe claves públicas que no controlas y las pasa a `crypto.createPublicKey()`, `crypto.verify()`, `crypto.publicEncrypt()` u otras funciones parecidas, una clave PEM con las cabeceras `Proc-Type: 4,ENCRYPTED` y `DEK-Info` hace que OpenSSL **pida una contraseña por la terminal**. Esa lectura es síncrona y bloquea el *event loop*: un `try/catch` no sirve porque la llamada nunca vuelve. Según el aviso, basta una petición pequeña.

## Las de severidad media y baja

- **TLS y mTLS (siete CVE):** sesiones TLS que se reanudan en un servicio o un dominio que no debería aceptarlas (CVE-2026-143937, CVE-2026-143947, CVE-2026-144277), contextos SNI que heredan la CA del contexto por defecto o ignoran su lista de revocación (CVE-2026-143938, CVE-2026-143940), un `checkServerIdentity` propio que no se ejecuta con `http.request()` y un `https.Agent` (CVE-2026-144276) y servidores que siguen atendiendo peticiones de un cliente rechazado con `socket.destroy()` en `'secureConnection'` (CVE-2026-144283).
- **HTTP/2 (dos CVE):** sesiones que se quedan abiertas tras un error de protocolo (CVE-2026-143884) y un cliente que hace que el servidor guarde en memoria más datos de los que permite `maxSessionMemory` (CVE-2026-143936). Las dos pueden agotar la memoria o los descriptores de archivo.
- **Credenciales del proxy en los logs (CVE-2026-144275):** si la URL del proxy no se puede interpretar, el usuario y la contraseña podían salir en los mensajes de error y en `stderr`.
- **`blockList` que desaparece (CVE-2026-143949, solo 24 y 26):** al pasar un `net.Server` a un *Worker*, se pierde la lista de direcciones bloqueadas sin ningún aviso.
- **Modelo de permisos (CVE-2026-143946, solo 26, y CVE-2026-123873, baja):** formas de leer o escribir archivos fuera de lo permitido con `--allow-fs-read` y `--allow-fs-write`.

Un detalle de contexto: el aviso atribuye el reporte de CVE-2026-144283 a Chris Rohlf «en colaboración con Claude y Anthropic Research».

## Cómo saber cuáles te tocan en tu proyecto

Esta sección es análisis propio, no parte del aviso. Todas las líneas tienen que actualizarse, pero la mayoría de estos fallos solo se activan si tu código usa ciertas APIs. Antes de decidir el orden, busca en tu código (sin `node_modules`):

```bash
grep -rnE "http2\.|respondWithFD|createSecureServer" --include=*.js --include=*.ts --include=*.mjs . | grep -v node_modules
```

Si no aparece nada, tu aplicación no sirve HTTP/2 desde Node. Es lo normal en una API con Express o NestJS detrás de Nginx, donde Nginx atiende el HTTP/2 del navegador y le pasa la petición a Node por HTTP/1.x. En ese caso CVE-2026-143941, CVE-2026-143884 y CVE-2026-143936 no te alcanzan por esa vía.

```bash
grep -rnE "createPublicKey|publicEncrypt|publicDecrypt|crypto\.verify|BEGIN PUBLIC KEY" --include=*.js --include=*.ts . | grep -v node_modules
```

Esto apunta a CVE-2026-143948. Lo que importa es **de dónde sale la clave**: si es una constante de tu proyecto o una variable de entorno, el riesgo es bajo. Si la sube un usuario o la trae un tercero (una integración que registra su llave pública para firmar *webhooks*, por ejemplo), esa es la ruta a parchear primero.

```bash
grep -rnE "requestCert|addContext|secureConnection|pskCallback|blockList|checkServerIdentity" --include=*.js --include=*.ts . | grep -v node_modules
```

Si esto encuentra algo, usas TLS mutuo, SNI con varios dominios o listas de bloqueo, y te tocan los fallos de autenticación. Son los más delicados porque no hacen ruido: no hay caída, solo alguien que entra donde no debería.

### Criterio para el orden

- **Primero:** servidores Node expuestos directo a internet con HTTP/2 o mTLS, y servicios que aceptan claves públicas de terceros.
- **Después:** APIs detrás de Nginx que solo usan HTTP/1.1 y no tocan claves ajenas. Igual van en la misma ventana de mantenimiento, pero no justifican un despliegue de emergencia.
- **Siempre:** los servidores con Node.js 20 o anterior. No hay parche, y la [migración a una LTS](/blog/nodejs-26-lts-lithium-actualizar/) ya no puede esperar.

## Qué hacer

### 1. Mira qué versión corres en cada entorno

```bash
node -v
```

Revisa el servidor, las imágenes de Docker, el CI y las plataformas administradas. Las versiones a buscar son 22.24.0, 24.24.0 o 26.15.0, o superiores dentro de su línea.

### 2. Actualiza

- **Con nvm:** `nvm install 22`, `nvm install 24` o `nvm install 26` instala la versión más reciente de esa línea.
- **Con Docker:** si fijaste una versión exacta en el `Dockerfile`, súbela a la corregida cuando la etiqueta oficial esté disponible, y reconstruye con `docker build --pull .`.
- **En GitHub Actions:** con `actions/setup-node`, añade `check-latest: true` para que el runner no use una versión vieja que tenga en caché.

### 3. Reinicia los procesos

Instalar no basta: PM2, systemd o el contenedor siguen corriendo el binario viejo hasta que reinicias. Para confirmar cuándo arrancó cada proceso:

```bash
ps -eo pid,lstart,cmd | grep "[n]ode"
```

## En resumen

1. Comprueba `node -v` en todos tus entornos.
2. Actualiza a 22.24.0, 24.24.0 o 26.15.0 y reinicia los procesos.
3. Busca en tu código HTTP/2, claves públicas de terceros y TLS mutuo para saber qué servicios van primero.
4. Si sigues en Node.js 20 o anterior, migra a una LTS: no recibe parches.
