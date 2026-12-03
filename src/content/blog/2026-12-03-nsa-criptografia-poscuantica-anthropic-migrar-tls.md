---
titulo: 'La NSA y ocho tecnológicas piden migrar ya a criptografía poscuántica: qué encontró Claude y qué hacer'
descripcion: 'Tras unos artículos de Anthropic sobre retículos, la NSA y ocho gigantes piden acelerar la criptografía poscuántica. Qué se sabe y cómo revisar tu servidor.'
fecha: 2026-12-03
categoria: tecnologia
michi: llave
etiquetas: ['Criptografía poscuántica', 'NSA', 'CISA', 'Anthropic', 'ML-KEM', 'TLS', 'OpenSSL', 'Nginx', 'Windows Server']
formato: reel
resumen:
    - 'Un modelo interno de Claude encontró un ataque cuántico **teórico** contra las matemáticas de ML-KEM y ML-DSA, los estándares poscuánticos de [NIST](nist).'
    - 'Los expertos lo llaman un ataque «galáctico»: necesitaría recursos que no existen. Hoy no rompe nada.'
    - 'Aun así, la NSA, CISA y ocho empresas, entre ellas Google, Apple, Microsoft y OpenAI, piden acelerar la migración **lo antes posible**.'
    - 'El riesgo real sigue siendo para RSA y curvas elípticas: un computador cuántico los rompería con muchos menos recursos.'
    - 'Revisa tu servidor: con [OpenSSL 3.5](OpenSSL tres punto cinco) o superior, Nginx ya ofrece por defecto un intercambio de claves **híbrido** poscuántico.'
fuentes:
    - titulo: 'CISA: Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (2 de diciembre de 2026)'
      url: 'https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities'
    - titulo: 'Anthropic: Joint statement on transition to post-quantum cryptography (2 de diciembre de 2026)'
      url: 'https://www.anthropic.com/news/joint-statement-post-quantum-cryptography'
    - titulo: 'Anthropic: Four papers on lattices, formalización en Lean 4 (repositorio formal-math)'
      url: 'https://github.com/anthropics/formal-math/tree/main/lattices'
    - titulo: 'Cryptography Incident Review Group: evaluación inicial (30 de noviembre de 2026)'
      url: 'https://cirg.org/statements/1/'
    - titulo: 'NCSC: Statement on recent post-quantum cryptography research (1 de diciembre de 2026)'
      url: 'https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research'
    - titulo: 'Cloudflare: PQ is still safe (1 de diciembre de 2026)'
      url: 'https://blog.cloudflare.com/pq-is-still-safe/'
    - titulo: 'Anthropic: Discovering cryptographic weaknesses (28 de julio de 2026)'
      url: 'https://www.anthropic.com/research/discovering-cryptographic-weaknesses'
    - titulo: 'CNBC: NSA urges faster encryption upgrades as AI discovery raises security risks (2 de diciembre de 2026)'
      url: 'https://www.cnbc.com/2026/12/02/nsa-post-quantum-cryptography-ai-risk.html'
    - titulo: 'Fortune: Days after Anthropic''s cryptography breakthrough, NSA urges national security systems to speed up quantum-safe upgrades (2 de diciembre de 2026)'
      url: 'https://fortune.com/2026/12/02/days-after-anthropics-cryptography-breakthrough-the-nsa-urges-national-security-systems-to-speed-up-quantum-safe-upgrades/'
    - titulo: 'NBC News: Tech giants issue urgent call to upgrade security over AI threat (3 de diciembre de 2026)'
      url: 'https://www.nbcnews.com/tech/tech-news/tech-giants-statement-upgrade-encryption-ai-advances-anthropic-nsa-rcna612556'
    - titulo: 'RFC 10024: PQ/T Hybrid Key Agreement Mechanisms for TLS 1.3 (agosto de 2026)'
      url: 'https://www.rfc-editor.org/rfc/rfc10024.html'
    - titulo: 'OpenSSL 3.5 release notes'
      url: 'https://openssl-library.org/news/openssl-3.5-notes/'
    - titulo: 'Documentación de Nginx: módulo ngx_http_ssl_module'
      url: 'https://nginx.org/en/docs/http/ngx_http_ssl_module.html'
    - titulo: 'Documentación de Node.js: módulo tls'
      url: 'https://nodejs.org/api/tls.html'
    - titulo: 'Microsoft: Windows TLS 1.3 and Post-Quantum Crypto FAQ'
      url: 'https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389'
    - titulo: 'Paquetes de Debian: openssl en trixie y bookworm'
      url: 'https://packages.debian.org/trixie/openssl'
---

En una semana pasó algo poco común: un hallazgo matemático de una IA terminó en un comunicado del gobierno de Estados Unidos y en una declaración conjunta de Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle. Todos dicen lo mismo: hay que pasarse a la criptografía poscuántica, y rápido.

La parte confusa es que el hallazgo **no rompe nada que se use hoy**. Vale la pena separar qué se sabe, qué no y qué tiene sentido hacer en un servidor normal.

## Qué pasó, en orden

| Fecha | Hecho |
| --- | --- |
| 16 de noviembre | Anthropic comparte resultados preliminares con un grupo de criptógrafos que luego forman el Cryptography Incident Review Group (CIRG). |
| 30 de noviembre | Anthropic publica cuatro artículos sobre retículos (*lattices*) con una formalización en Lean 4. El CIRG publica su evaluación inicial. |
| 1 de diciembre | El NCSC del Reino Unido y Cloudflare dicen que los estándares desplegados siguen siendo seguros. |
| 2 de diciembre | La NSA, CISA y la Oficina del Director Nacional de Ciberseguridad (ONCD) publican una declaración conjunta. Ese mismo día, las ocho empresas publican la suya. |

## Qué encontró Claude

Según el repositorio publicado por Anthropic, los resultados los descubrió **un modelo interno de investigación de Claude** y la formalización en Lean también la escribieron modelos de IA. El artículo principal se titula *Galactic quasi-polynomial quantum algorithms for integral and module lattices*.

En palabras simples: describe un algoritmo **cuántico** que resuelve ciertos problemas de retículos estructurados en tiempo cuasipolinomial. Esos problemas (variantes de Module-LWE y Module-SIS) son la base matemática de **ML-KEM** (el estándar de NIST para intercambio de claves) y **ML-DSA** (el de firmas digitales). Por eso el ruido.

El propio repositorio lo aclara: los resultados son asintóticos y los algoritmos no son prácticos con los parámetros de ML-KEM y ML-DSA. El CIRG llamó «galáctica» la escala del ataque y explicó por qué: la ventaja crece con el grado del polinomio, pero ML-KEM y ML-DSA lo dejan fijo en 256 y suben la seguridad por otra vía. Cloudflare calculó que el algoritmo necesitaría miles de millones de cúbits lógicos y un costo superior a 2^1000 operaciones con los parámetros desplegados.

Hay incluso una buena noticia: según el CIRG, otros de los artículos refuerzan la confianza en los retículos **no estructurados**, en los que no se encontró ninguna mejora cuántica.

No es la primera vez. En julio, Anthropic ya había publicado un ataque hecho con Claude Mythos Preview contra HAWK, un candidato a firma poscuántica que no está desplegado, y una mejora sobre una versión reducida de AES.

## Qué dijo el gobierno de Estados Unidos

Hubo dos mensajes el 2 de diciembre, y suenan distinto:

- **La NSA**, según CNBC, dijo que estos avances, sumados a las preocupaciones que ya existían por la computación cuántica, representan «una amenaza significativa» para los sistemas criptográficos que protegen información sensible, y pidió acelerar la transición.
- **La declaración conjunta de NSA, CISA y ONCD**, publicada en el sitio de CISA, dice que los modelos de frontera resolvieron problemas matemáticos que afectan a la criptografía, pero que, tras consultar a las empresas, estos avances «no representan una amenaza inmediata y generalizada». También recuerda la orden ejecutiva 14412 de junio, que busca acelerar la preparación poscuántica.

Las ocho empresas respaldaron esa guía y pidieron adoptar los algoritmos de NIST y «acelerar la migración lo antes posible».

## Lo que no se sabe

Aquí hay que ser cuidadosos. La NSA habló de «descubrimientos», en plural, y de varias empresas de IA. Según NBC News, eso llevó a algunos expertos a sospechar que hay hallazgos que no se han publicado, y Matthew Prince, CEO de Cloudflare, escribió que a las empresas les informaron de algo importante que todavía no pueden compartir. Ninguna fuente oficial ha dicho qué es ni a qué algoritmo afecta.

El mercado reaccionó: según NBC News, bitcoin cayó cerca de 10 %, hasta unos 55.300 dólares.

## La paradoja: el ataque es contra ML-KEM y la recomendación es usar ML-KEM

Esto es análisis a partir de las fuentes, y es la clave para entender la noticia.

RSA y las curvas elípticas, que protegen casi todo el tráfico de internet, se pueden romper con un computador cuántico usando el algoritmo de Shor, y con muchísimos menos recursos que el ataque galáctico de Anthropic. Cloudflare lo dice sin rodeos: es mucho más probable que un computador cuántico rompa primero curvas elípticas y RSA que retículos. El CIRG y el NCSC llegan a la misma conclusión: frenar la migración dejaría a las organizaciones más tiempo con lo que es más fácil de romper.

Además, la recomendación no es cambiar una cosa por otra, sino usar **esquemas híbridos**. El RFC 10024, publicado en agosto, define grupos como `X25519MLKEM768`, que combinan una curva clásica con ML-KEM. La seguridad se mantiene mientras **al menos uno** de los dos componentes resista. Si mañana alguien rompe ML-KEM, sigue X25519; si llega el computador cuántico, sigue ML-KEM.

¿Por qué la prisa si no hay amenaza inmediata? Según Fortune, la NSA advirtió que los adversarios ya están recolectando información cifrada para descifrarla cuando tengan la capacidad. Es decir, el tráfico que alguien guarde hoy podría leerse dentro de unos años. Para eso lo que importa es el **intercambio de claves** de TLS, y eso sí lo puedes revisar hoy.

## Cómo comprobarlo en tu servidor

### Paso 1: mira qué OpenSSL usas

ML-KEM llegó a OpenSSL en la versión **3.5.0** (abril de 2025). Desde esa versión, los grupos que OpenSSL ofrece por defecto prefieren el híbrido `X25519MLKEM768`. Con versiones anteriores, no hay intercambio poscuántico.

```bash
openssl version
nginx -V 2>&1 | grep -i openssl
node -p "process.versions.openssl"
```

El segundo comando muestra con qué OpenSSL se compiló Nginx. El tercero, el OpenSSL que trae Node.js, que no depende del sistema: por ejemplo, Node 22.23.5 trae OpenSSL 3.5.9.

En Debian, la diferencia está en la versión del sistema: **Debian 13 (trixie)** trae OpenSSL 3.5.9 y **Debian 12 (bookworm)** se queda en 3.0.22.

### Paso 2: revisa la configuración de Nginx

La directiva `ssl_ecdh_curve` tiene por defecto el valor `auto`, que usa la lista integrada de OpenSSL. Si tu Nginx usa OpenSSL 3.5 o superior y **no** tienes esa directiva escrita a mano, ya ofreces el híbrido. Búscala:

```bash
grep -rn "ssl_ecdh_curve" /etc/nginx/
```

Si aparece con una lista fija (por ejemplo `X25519:prime256v1:secp384r1`, típica de generadores de configuración viejos), el híbrido queda fuera. Puedes ponerlo de primero:

```nginx
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1:secp384r1;
```

Luego `nginx -t` y recarga el servicio.

### Paso 3: pruébalo desde afuera

Desde una máquina con OpenSSL 3.5 o superior:

```bash
echo | openssl s_client -connect tudominio.com:443 -servername tudominio.com 2>/dev/null | grep -E "Negotiated TLS1.3 group|Peer Temp Key"
```

Si responde `Negotiated TLS1.3 group: X25519MLKEM768`, tu servidor ya negocia el intercambio híbrido. Si aparece `Peer Temp Key: X25519`, sigue en lo clásico.

### En Windows Server e IIS

Microsoft agregó los grupos híbridos de ML-KEM a TLS 1.3 en Windows Server 2025 con la actualización KB5099536 de julio, pero **no vienen activos por defecto**. Según su guía, se activan desde PowerShell con permisos de administrador:

```powershell
Enable-TlsEccCurve -Name "X25519_MLKEM768" -Position 0
```

Si el servidor se administra por directiva de grupo, hazlo por ahí: la directiva sobrescribe el comando. Cliente y servidor tienen que soportarlo.

## Qué cambia en un caso típico

- **Sitio detrás de Cloudflare.** Cloudflare activó el cifrado poscuántico para todos los sitios en 2022 y dice que hoy el 73 % del tráfico humano que recibe va cifrado así. Lo que queda por revisar es el tramo entre Cloudflare y tu servidor.
- **VPS con Debian 12 y Nginx.** No ofreces intercambio poscuántico. Pasar a Debian 13 lo resuelve sin cambiar la configuración, si no fijaste `ssl_ecdh_curve`. Planéalo, pero no tiene que ser esta noche.
- **Hosting compartido.** No controlas OpenSSL. Haz la prueba del paso 3 y, si no aparece el híbrido, pregúntale a tu proveedor cuándo lo tendrá.
- **APIs que guardan datos sensibles por años**, como historias clínicas o datos financieros, son las que más se benefician de adelantar el cambio, por el riesgo de recolectar ahora y descifrar después.

## En resumen

1. Un modelo interno de Claude encontró un ataque cuántico teórico contra la matemática de ML-KEM y ML-DSA. Con los parámetros reales no es práctico.
2. La NSA, CISA y ocho empresas grandes piden acelerar la migración a criptografía poscuántica, aunque dicen que no hay amenaza inmediata.
3. Todavía no se sabe si hay otros hallazgos sin publicar.
4. Lo urgente es el intercambio de claves: usa el híbrido `X25519MLKEM768`, que sigue protegiendo aunque falle una de sus dos partes.
5. Revisa tu versión de OpenSSL, busca `ssl_ecdh_curve` en Nginx y prueba tu dominio con `openssl s_client`. En Windows Server 2025, actívalo con `Enable-TlsEccCurve`.
