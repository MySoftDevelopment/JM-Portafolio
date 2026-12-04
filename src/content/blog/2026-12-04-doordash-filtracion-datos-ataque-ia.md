---
titulo: 'Hackeo a DoorDash con herramientas de IA: qué datos se expusieron y cómo detectar un ataque así'
descripcion: 'DoorDash dice que atacantes usaron herramientas de IA automatizadas para sacar datos de contacto de usuarios. Qué se sabe y qué recomienda CISA para detectarlo.'
fecha: 2026-12-04
categoria: ciberataques
michi: candado
etiquetas: ['DoorDash', 'filtración de datos', 'agentes de IA', 'CISA', 'ARTEX', 'phishing', 'Nginx', 'Laravel']
formato: carrusel
resumen:
    - '**DoorDash** confirmó que atacantes usaron herramientas de IA automatizadas para entrar a sus sistemas y sacar datos de usuarios.'
    - 'Se expusieron sobre todo nombres, correos, teléfonos y direcciones de entrega. No contraseñas, ni tarjetas, ni cuentas bancarias.'
    - 'Según la prensa, afecta a usuarios de Estados Unidos, Canadá, Australia y Nueva Zelanda. DoorDash no dice cuántos.'
    - 'Si usas DoorDash, cuidado con el **phishing**: con tu nombre y dirección, un mensaje falso puede parecer real.'
    - 'Si desarrollas, [CISA](cisa) pide vigilar **ráfagas** de peticiones y muchos errores seguidos de un acierto: así se ve un agente atacando.'
fuentes:
    - titulo: 'DoorDash: What to know about a recent DoorDash security incident'
      url: 'https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident'
    - titulo: 'CISA: Defending Against Malicious Use of Agentic Offensive Frameworks (30 de noviembre de 2026)'
      url: 'https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks'
    - titulo: 'Canadian Centre for Cyber Security: Cyber threat actors increasingly use automated and AI-enabled tools in cyber attacks'
      url: 'https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks'
    - titulo: 'BleepingComputer: DoorDash discloses data breach caused by AI-powered cyberattack (3 de diciembre de 2026)'
      url: 'https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/'
    - titulo: 'SecurityWeek: DoorDash User Information Compromised in AI-Assisted Attack (4 de diciembre de 2026)'
      url: 'https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/'
    - titulo: 'SecurityWeek (AP): Canada Confirms Government Data Stolen in Cyberattack as Carney Warns of AI Threat (2 de diciembre de 2026)'
      url: 'https://www.securityweek.com/canada-confirms-government-data-stolen-in-cyberattack-as-carney-warns-of-ai-threat/'
---

DoorDash, la plataforma de domicilios, publicó el 3 de diciembre un aviso para sus usuarios: en noviembre descubrió que personas no autorizadas **usaron herramientas de IA automatizadas** para entrar a sus sistemas y llevarse información de usuarios.

La noticia llega en la misma semana en que Canadá confirmó el robo de documentos del gobierno en un ataque parecido y pocos días después de que CISA publicara una alerta sobre este tipo de herramientas. Hace dos semanas contamos [el caso de la Comisión Europea](/blog/comision-europea-ataque-ia-artex/): el patrón ya no es una rareza.

## Qué confirmó DoorDash

Esto es lo que dice la página oficial del incidente, publicada en el centro de ayuda de DoorDash:

- En noviembre detectó el acceso no autorizado, lo cortó, abrió una investigación y parcheó los sistemas afectados.
- Su investigación indica que los atacantes «usaron herramientas de IA automatizadas para obtener acceso».
- Avisó a la policía y contrató una firma independiente de ciberseguridad.
- No sabe quién está detrás ni con qué motivo.
- No tiene evidencia de que los datos se hayan usado para hacerle daño a nadie.

DoorDash también dice que ya usaba IA para encontrar y corregir vulnerabilidades y que va a ampliar ese trabajo con lo que aprendió del incidente.

## Qué datos se expusieron

| Dato | ¿Expuesto? |
| --- | --- |
| Nombre, correo, teléfono | Sí |
| Dirección de entrega o punto de entrega | Sí |
| Número de entregas, fecha de la primera entrega y algunos bonos por referidos | Sí, para un grupo «relativamente pequeño» de repartidores (Dashers) |
| Contraseñas | No |
| Número completo de cuenta bancaria o datos de tarjeta | No |
| Documento de identidad o licencia de conducción de los repartidores | No |

Según DoorDash, la «gran mayoría» de lo expuesto es información de contacto.

## Lo que reportó la prensa y DoorDash no detalla en su aviso

Estos datos vienen de medios y no del aviso oficial, así que tómalos como lo que son:

- **Fechas.** Según BleepingComputer, los atacantes estuvieron sondeando los sistemas de DoorDash en busca de vulnerabilidades entre el 22 de octubre y el 25 de noviembre de 2026. DoorDash no ha dicho cuándo entraron exactamente.
- **Países.** Según SecurityWeek, los usuarios afectados están en Estados Unidos, Canadá, Australia y Nueva Zelanda, y Deliveroo y Wolt no se vieron afectados.
- **Cuántos.** Nadie lo sabe todavía. DoorDash no ha publicado el número de personas afectadas.
- **Cómo.** BleepingComputer dice que, en sus preguntas frecuentes, DoorDash confirmó que las herramientas de IA se usaron para explotar una vulnerabilidad. Cuál, no se sabe.

## No es un caso aislado

En las últimas semanas, varias víctimas grandes han dicho lo mismo:

| Víctima | Qué pasó | Fuente |
| --- | --- | --- |
| Comisión Europea | Ataque detectado el 22 de octubre; apagó varias aplicaciones como precaución | Comisión Europea ([nuestra entrada](/blog/comision-europea-ataque-ia-artex/)) |
| Gobierno de Canadá | Según AP, unos 125.000 documentos afectados en el sistema de permisos de exportación del ministerio de Relaciones Exteriores, y 4.600 personas y organizaciones notificadas | AP, vía SecurityWeek |
| DoorDash | Datos de contacto de usuarios; cifra sin publicar | DoorDash |

En su alerta del 30 de noviembre, CISA dice que ya respondió a «numerosos» incidentes con lo que llama *agentic offensive frameworks*: herramientas basadas en modelos de lenguaje que automatizan etapas de un ataque. Nombra cinco: ARTEX, Cairn, PentAGI, HexStrike y Cyber Strike AI. DoorDash no ha dicho qué herramienta usaron contra ella.

El dato más útil de esa alerta es este: según CISA, estas herramientas **no cambian las técnicas** de los atacantes ni las vulnerabilidades que buscan. Lo que cambian es la velocidad y la cantidad de objetivos. El Centro Canadiense de Ciberseguridad lo pone en cifras: en algunos casos que observó, pasaron menos de tres horas entre elegir el objetivo y tener acceso privilegiado a sistemas en la nube.

## Si eres usuario de DoorDash

DoorDash no opera en Colombia, pero si tienes cuenta en Estados Unidos, Canadá, Australia o Nueva Zelanda, o trabajas como repartidor allá, esto es lo que conviene hacer:

1. **No hace falta cambiar la contraseña** por este incidente, según DoorDash, porque no se expuso. Si la repites en otros sitios, cámbiala igual.
2. **Desconfía de mensajes que usan tus datos reales.** Con tu nombre, teléfono y dirección, un correo o un SMS falso puede parecer legítimo. DoorDash advierte que la IA hace que las estafas se vean más pulidas: un mensaje bien escrito no prueba que sea real.
3. **Nunca compartas códigos de inicio de sesión.** DoorDash dice que jamás te pedirá la contraseña ni esos códigos.
4. **Si dudas, entra por la app**, no por el enlace del mensaje. DoorDash habilitó una línea de atención en inglés, francés y español; los números están en su aviso oficial.

## Qué aprender si desarrollas: cómo se ve un agente atacando

Las entradas anteriores sobre [ARTEX y WorkOS](/blog/agente-ia-artex-workos-filtracion-credencial/) y sobre la Comisión Europea se centraron en cerrar puertas. Esta vez vale la pena mirar el otro lado, porque es donde CISA y el Centro Canadiense ponen el énfasis: **detectar** el ataque mientras ocurre. En el caso de DoorDash, según la prensa, el sondeo duró más de un mes.

Este análisis aterriza esas recomendaciones en un caso típico: una app Laravel o un sitio PHP detrás de Nginx en un VPS con Debian.

### 1. Busca ráfagas por IP y por minuto

Un agente hace muchas peticiones en poco tiempo. Con el formato de log por defecto de Nginx, esto cuenta las peticiones por IP y por minuto y muestra las más altas:

```bash
awk '{print $1, substr($4, 2, 17)}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20
```

Si una IP aparece con cientos de peticiones en un mismo minuto contra una app que normalmente recibe decenas, eso merece una mirada.

### 2. Busca muchos errores seguidos de un acierto

El Centro Canadiense recomienda vigilar «muchos fallos seguidos de un éxito». En un log de Nginx, el primer paso es ver qué IP acumula más respuestas 4xx:

```bash
awk '$9 ~ /^4/ {print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20
```

Luego revisa qué hizo esa IP después:

```bash
grep '^203.0.113.10 ' /var/log/nginx/access.log | awk '$9 ~ /^2/' | tail -20
```

Cambia la IP de ejemplo por la que encontraste. Un 200 en una ruta de API después de cientos de 404 es la firma de alguien que estaba probando rutas hasta dar con una.

### 3. Pon un límite que lo frene

Detectar no basta si el agente puede seguir a la misma velocidad. En Laravel, el middleware `throttle` limita las peticiones por minuto; aplícalo también a las rutas de API que devuelven datos de usuarios, no solo al login. En Nginx, la directiva `limit_req` cumple la misma función antes de que la petición llegue a PHP.

### 4. Mira las conexiones de salida

CISA pide vigilar el tráfico saliente que se sale de lo normal. Una forma rápida de ver qué conexiones tiene abiertas tu servidor ahora mismo:

```bash
ss -tnp state established
```

Si el proceso de PHP-FPM tiene conexiones a destinos que no reconoces, investígalo.

### 5. Decide antes quién puede apagar qué

Las dos agencias insisten en que alguien tenga autorización previa para aislar una cuenta, un servicio o un servidor sin esperar una reunión. En una pyme sin equipo de sistemas, eso puede ser tan simple como dejar por escrito quién puede rotar las claves de la base de datos o apagar la API a medianoche. Con ataques que avanzan en horas, la demora en decidir cuesta datos.

## La lección para quien desarrolla

Lo que se llevaron de DoorDash no fueron contraseñas ni tarjetas, sino datos de contacto. Parecen menos graves, pero son la materia prima del phishing dirigido, y suelen estar en tablas y endpoints que nadie considera sensibles. Si tu API devuelve nombre, teléfono y dirección de otros usuarios, trátala como si devolviera datos de pago: con autorización por registro, límite de peticiones y logs que alguien revise. En Colombia, además, esos datos son datos personales bajo la Ley 1581, y su manejo tiene obligaciones aunque no incluyan nada financiero.

## En resumen

1. DoorDash confirmó que atacantes usaron herramientas de IA automatizadas para sacar datos de usuarios, sobre todo de contacto.
2. No se expusieron contraseñas, tarjetas ni cuentas bancarias, y DoorDash no ha dicho cuántas personas están afectadas.
3. Si tienes cuenta, desconfía de mensajes que usan tus datos reales y no compartas códigos de acceso.
4. Según CISA, estas herramientas no inventan técnicas nuevas: hacen lo mismo de siempre, más rápido y contra más objetivos.
5. En tu servidor, revisa los logs buscando ráfagas y errores seguidos de aciertos, limita las peticiones en las rutas que devuelven datos de usuarios y define de antemano quién puede cortar el acceso.
