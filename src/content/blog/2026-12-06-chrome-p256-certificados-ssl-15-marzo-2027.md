---
titulo: 'Chrome dejará de confiar en certificados emitidos con claves P-256 desde el 15 de marzo: cómo revisar tu sitio'
descripcion: 'Chrome bloqueará los sitios cuyo certificado venga de una CA con clave ECDSA P-256 desde el 15 de marzo de 2027. A quién afecta y cómo revisarlo hoy.'
fecha: 2026-12-06
categoria: ecosistema
michi: reloj
etiquetas: ['Chrome', 'Firefox', 'TLS', 'Certificados SSL', 'ECDSA P-256', "Let's Encrypt", 'Google Trust Services', 'Criptografía poscuántica', 'Nginx']
formato: carrusel
resumen:
    - 'Desde el **15 de marzo de 2027**, Chrome dejará de confiar en las autoridades de certificación que firman con claves ECDSA [P-256](pe doscientos cincuenta y seis).'
    - 'Si la cadena del certificado de tu sitio pasa por una de ellas, quien entre con Chrome verá una advertencia de página completa.'
    - 'Lo que cuenta es la clave de la autoridad que firma, no la de tu servidor: renovar con la misma autoridad no basta.'
    - 'Los certificados de **Let''s Encrypt** no se ven afectados: sus intermediarios ECDSA usan claves de 384 bits. Google Trust Services sí y ya está cambiando.'
    - 'Revisa la cadena de tu sitio con [OpenSSL](open ese ese ele) y, si aparece una autoridad con clave de 256 bits, pide un certificado nuevo antes de marzo.'
fuentes:
    - titulo: 'Google, Chrome Security Team: Keeping HTTPS connections safe in Chrome (3 de diciembre de 2026)'
      url: 'https://blog.google/security/keeping-https-connections-safe-in-chrome/'
    - titulo: 'Mozilla: Accelerating our post-quantum transition (3 de diciembre de 2026)'
      url: 'https://blog.mozilla.org/en/mozilla/post-quantum-transition/'
    - titulo: "Let's Encrypt: Cryptographic Algorithm Plans and Recommendations (3 de diciembre de 2026)"
      url: 'https://letsencrypt.org/2026/12/03/crypto-algorithms.html'
    - titulo: 'Google Trust Services: actualización de los valores por defecto de sus CA emisoras (diciembre de 2026)'
      url: 'https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults'
    - titulo: 'Google Trust Services: página de estado del incidente de emisión ECDSA (3 de diciembre de 2026)'
      url: 'https://status.pki.goog/incidents/VSQyEJ7pzBoGYGBAkbUG'
    - titulo: 'Anthropic y OpenAI: Joint statement on recent advances in cryptography (5 de diciembre de 2026)'
      url: 'https://www.anthropic.com/news/joint-statement-cryptography'
    - titulo: 'Certbot: guía de uso, claves RSA y ECDSA'
      url: 'https://eff-certbot.readthedocs.io/en/stable/using.html'
    - titulo: 'BleepingComputer: Google Chrome to block ECDSA P-256 CA certs amid cryptography warnings (4 de diciembre de 2026)'
      url: 'https://bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings'
---

El equipo de seguridad de Chrome anunció que, **a partir del 15 de marzo de 2027, Chrome dejará de confiar en las autoridades de certificación (CA) cuyas claves usan ECDSA P-256**, también llamada secp256r1 o prime256v1. Desde esa fecha, quien entre con Chrome a un sitio cuyo certificado encadene con una de esas CA verá una advertencia de página completa en lugar del sitio.

El anuncio es del 3 de diciembre, el mismo día en que publicamos [lo que pidieron la NSA y ocho tecnológicas sobre la criptografía poscuántica](/blog/nsa-criptografia-poscuantica-anthropic-migrar-tls/). El viernes 5 se sumó otra pieza: Anthropic y OpenAI publicaron un comunicado conjunto en el que dicen haber encontrado debilidades en parte de la criptografía que protege internet. Para quien tiene un sitio en HTTPS, lo concreto es la fecha límite: quedan 99 días.

## Qué anunció Chrome

Según el blog de seguridad de Google:

- Desde el 15 de marzo de 2027, Chrome «tiene la intención de dejar de confiar» en claves de CA que usen ECDSA P-256.
- Los sitios cuyo certificado TLS encadene con una de esas CA mostrarán una advertencia de página completa.
- Chrome dice que ya se comunicó con todas las CA que tienen claves afectadas.
- A los dueños de sitios les pide revisar si algún certificado de su cadena tiene una clave de CA P-256 y, si es así, conseguir un reemplazo con su CA o su proveedor de hosting antes de la fecha. El reemplazo debe venir de una CA sin claves P-256, idealmente una que cumpla CNSA 1.0, el conjunto de algoritmos que exige la NSA para sistemas de seguridad nacional.
- Además, **recomienda con fuerza** (sin exigirlo) que los sitios dejen de usar P-256 en la clave de su propio servidor y activen el intercambio de claves híbrido X25519MLKEM768.
- Chrome soportará Merkle Tree Certificates, su camino hacia certificados poscuánticos, y espera que las CA los ofrezcan a comienzos de 2027.

La razón que da es acelerar la migración a criptografía poscuántica por una «urgencia mayor». No dice que P-256 esté roto, y ninguno de los comunicados oficiales que citamos lo dice. Según BleepingComputer, tampoco está claro si la decisión tiene relación con los hallazgos que las empresas de IA reportaron al gobierno de Estados Unidos.

## Qué dijeron Mozilla, Anthropic y OpenAI

**Mozilla** fue menos tajante. En su blog explica que la mayoría de certificados raíz e intermedios ya usan P-384 o RSA-4096, que está evaluando cómo retirar algoritmos más débiles como P-256 de la infraestructura web y que coordinará con las CA afectadas antes de anunciar un plan. No dio fecha. Lo que sí cambia en Firefox es el intercambio de claves: seguirá prefiriendo X25519MLKEM768 y, cuando el servidor no lo soporte, pondrá P-384 por delante de X25519 y de P-256.

**Anthropic y OpenAI**, en su comunicado del 5 de diciembre, dicen que investigadores de ambas empresas encontraron por separado debilidades en criptografía de uso amplio mientras probaban modelos no publicados. Aclaran que no afectan a los estándares poscuánticos de NIST, que no son una amenaza inmediata para el público y que las reportaron al gobierno de Estados Unidos. No nombran los algoritmos ni publican los métodos. Ambas adelantan la migración poscuántica de sus propios sistemas al primer semestre de 2027.

## A quién afecta: lo que importa es la CA, no tu clave

Este es el punto que más confusión va a generar. La regla de Chrome mira las **claves de las autoridades de la cadena**, no la clave de tu servidor. Dos consecuencias:

1. Si tu certificado lo firma un intermediario con clave P-256, **renovarlo con la misma CA no lo arregla** mientras la CA siga usando ese intermediario.
2. Si tu servidor usa una clave P-256 pero la CA que firma tiene una clave P-384 o RSA, Chrome no lo bloqueará en marzo. Igual te recomienda cambiarla.

Así quedan las CA que publicaron su situación:

| CA | Situación según su anuncio |
| --- | --- |
| Let's Encrypt | Sus raíces e intermediarios ECDSA usan claves de 384 bits y sus intermediarios RSA, de 2048. No depende de P-256 en la cadena. Recomienda que los clientes ACME pidan por defecto certificados ECDSA de 384 bits o RSA de 3072 |
| Google Trust Services (GTS) | Sus intermediarios ECDSA de emisión usan P-256. Dice que los revocará en los próximos 90 días, frenó temporalmente la emisión ECDSA y cambió el perfil por defecto para que encadene con GTS R1, su raíz RSA. Su cadena RSA no se ve afectada |

Para las demás CA, la forma segura de saberlo es revisar tu propia cadena, como se explica abajo. Según BleepingComputer, el medio encontró cadenas con CA P-256 en sitios de Google, Cloudflare, OpenAI, la API de Anthropic y el FBI, lo que da una idea de lo extendido que está.

## Cómo comprobarlo en tu sitio

### 1. Mira la cadena con OpenSSL

En cualquier Linux, macOS o en el WSL de Windows, cambia `tudominio.com` por tu dominio:

```bash
openssl s_client -connect tudominio.com:443 -servername tudominio.com -showcerts </dev/null 2>/dev/null \
  | grep -E '^ *[0-9]+ s:|^ +i:|a:PKEY'
```

Con OpenSSL 3 la salida muestra cada certificado de la cadena con su clave (sirve también para sitios en IIS, porque se consulta desde afuera). Algo así:

```text
 0 s:CN = tudominio.com
   i:C = US, O = Ejemplo CA, CN = Intermedia ECC
   a:PKEY: id-ecPublicKey, 384 (bit); sigalg: ecdsa-with-SHA256
 1 s:C = US, O = Ejemplo CA, CN = Intermedia ECC
   i:C = US, O = Ejemplo CA, CN = Raiz ECC
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: ecdsa-with-SHA384
```

La línea `0` es tu certificado; desde la `1` en adelante están las CA. **Si alguna de la `1` hacia abajo dice `id-ecPublicKey, 256 (bit)`, tu cadena depende de una CA P-256** y te toca cambiarla. En el ejemplo, la clave de tu servidor es de 384 bits, pero la intermedia es de 256: Chrome la bloquearía igual.

La raíz casi nunca la envía el servidor, así que la línea que más importa es la del intermediario.

### 2. Revisa también lo que no es la web pública

Paneles administrativos, APIs que consumen apps móviles, webhooks y servicios internos con certificado público también pasan por la misma regla cuando alguien entra con Chrome. Y si una app de React Native o un backend en Node.js tiene **fijado** un certificado intermedio (pinning), el cambio de CA lo puede romper aunque Chrome no tenga nada que ver. GTS lo advierte de forma explícita: no fijes certificados intermedios.

## Qué cambia en un caso típico de aquí

Esta parte es análisis a partir de los anuncios anteriores.

- **VPS con Debian, Nginx y Certbot.** Es el caso más tranquilo. Certbot usa Let's Encrypt y, desde su versión 2.0, genera claves ECDSA P-256 para el servidor; como sus intermediarios ECDSA son P-384, la regla de marzo no te afecta. Si quieres seguir la recomendación de Chrome y de Let's Encrypt de dejar P-256 también en tu servidor, la guía de Certbot permite elegir el tipo de clave y la curva al renovar:

```bash
sudo certbot renew --cert-name tudominio.com --key-type ecdsa --elliptic-curve secp384r1 --force-renewal
```

Haz la prueba primero en un dominio que no sea crítico y recarga Nginx después.

- **Hosting compartido con SSL «gratis» o un CDN delante.** Ahí no eliges la CA: la elige tu proveedor. Corre el comando del paso 1 contra tu dominio. Si aparece un intermediario de 256 bits, abre un ticket y pregunta cuándo lo cambian. No des por hecho que ya lo hicieron sin confirmarlo.
- **Certificado comprado a una CA comercial.** Pregunta a la CA si tu emisor usa una clave P-256 y, si es así, pide la reemisión desde un emisor que no sea P-256.

## Criterio para decidir

- **Si tu cadena tiene una CA P-256:** cámbiala ya. No esperes a la última renovación antes del 15 de marzo; una renovación fallida en la semana equivocada es un sitio caído para todos los usuarios de Chrome.
- **Si tu cadena está limpia pero tu servidor usa P-256:** no hay bloqueo en marzo. Pasa a P-384 o RSA 3072 en la próxima renovación normal, sin afán.
- **Si usas Let's Encrypt con RSA:** tampoco hay bloqueo. Let's Encrypt dice que podría pasar sus intermediarios RSA a 3072 o 4096 bits más adelante; si fijas certificados en alguna app, prepárate para ese cambio.
- **En cualquier caso:** activa el intercambio híbrido X25519MLKEM768 en Nginx, que ya explicamos en [la entrada sobre la NSA y la criptografía poscuántica](/blog/nsa-criptografia-poscuantica-anthropic-migrar-tls/). Es lo que Chrome y Mozilla recomiendan contra el riesgo de que alguien guarde hoy tráfico cifrado para descifrarlo después.

## En resumen

1. Desde el 15 de marzo de 2027, Chrome mostrará una advertencia de página completa en los sitios cuyo certificado venga de una CA con clave ECDSA P-256.
2. Lo que cuenta es la clave de la CA, no la de tu servidor: renovar con el mismo emisor no basta si sigue siendo P-256.
3. Let's Encrypt no se ve afectado; Google Trust Services sí y ya está pasando sus emisiones a su raíz RSA.
4. Revisa tu cadena con `openssl s_client -showcerts` y busca intermediarios con `id-ecPublicKey, 256 (bit)`.
5. Si aparece uno, pide un certificado nuevo a tu CA o a tu hosting ahora, no en marzo, y aprovecha para activar el intercambio de claves híbrido poscuántico.
