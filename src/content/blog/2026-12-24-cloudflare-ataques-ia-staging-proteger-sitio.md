---
titulo: 'Cloudflare ve 3.000 % más llamadas por ataques con IA: van por tus sitios de staging y previews'
descripcion: 'Cloudflare dice que los ataques con agentes de IA dispararon sus llamadas de respuesta a incidentes. Cómo entran, qué atacan y qué revisar hoy en tu proyecto.'
fecha: 2026-12-24
categoria: ciberataques
michi: robot
etiquetas: ['Cloudflare', 'agentes de IA', 'ARTEX', 'staging', 'rate limiting', 'Laravel', 'Nginx', 'ciberataques']
formato: carrusel
resumen:
    - 'Cloudflare dice que las llamadas a su equipo de respuesta a incidentes subieron **3.000 %** desde el 1 de diciembre, por ataques hechos con agentes de IA.'
    - 'Los atacantes van primero por lo que nadie vigila: sitios de staging, pruebas, QA y vistas previas de cada pull request.'
    - 'Los agentes leen tus mensajes de error y ajustan el ataque en segundos, hasta que la petición pasa.'
    - 'En un caso, un solo token de solo lectura sacó **más de 28 GB** en unas 10 horas.'
    - 'Revisa hoy: inventario de subdominios, staging detrás de login, modo debug apagado y límites de peticiones por token, no solo por [IP](i pe).'
fuentes:
    - titulo: 'Cloudflare: Lessons from the front lines: Defending against AI-powered cyber attacks (22 de diciembre de 2026)'
      url: 'https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/'
    - titulo: 'TechCrunch: Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off (23 de diciembre de 2026)'
      url: 'https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/'
    - titulo: 'Documentación de Laravel 12: Rate Limiting'
      url: 'https://laravel.com/docs/12.x/routing#rate-limiting'
    - titulo: 'Documentación de Laravel 12: Debug Mode'
      url: 'https://laravel.com/docs/12.x/configuration#debug-mode'
    - titulo: 'Documentación de Nginx: módulo ngx_http_limit_req_module'
      url: 'https://nginx.org/en/docs/http/ngx_http_limit_req_module.html'
---

El 22 de diciembre, el equipo de inteligencia de amenazas de Cloudflare publicó un informe con un dato que resume cómo terminó el año: las llamadas a su unidad de respuesta a incidentes, REACT, subieron **3.000 %** desde el 1 de diciembre. La causa, según la empresa, es que varios grupos ya usan **marcos ofensivos con agentes de IA** para acelerar sus campañas, y algunos Estados los usan contra objetivos de gobierno.

En noviembre contamos cómo un agente basado en ARTEX [entró a WorkOS](/blog/agente-ia-artex-workos-filtracion-credencial/) y cómo la [Comisión Europea](/blog/comision-europea-ataque-ia-artex/) apagó aplicaciones por un ataque hecho con IA. Lo nuevo del informe de Cloudflare es el detalle: muestra por dónde entran estos agentes, y casi siempre es por una puerta que el equipo de desarrollo dejó abierta.

## Qué dice Cloudflare

Cloudflare resume lo que vio en cuatro tendencias:

- **Los entornos que no son producción son el blanco principal.** Staging, desarrollo, pruebas, QA, portales de aceptación de usuarios, URLs públicas de vista previa de cada pull request y APIs regionales olvidadas. Suelen tener código de producción, credenciales o copias de datos reales, pero sin el monitoreo, los parches ni los controles de acceso de producción.
- **Las credenciales robadas en masa inclinan la balanza.** Un agente puede recorrer listas enormes de usuarios y contraseñas hasta que una funcione.
- **Los mensajes de error se volvieron un mapa.** Lo que sirve para depurar le dice al agente qué cambiar en el siguiente intento.
- **La inyección SQL ya no es el ataque más efectivo.** Ahora pesan más las fallas de lógica de negocio, el CSRF, la validación de tokens y los saltos de MFA.

TechCrunch, que reportó el informe el 23 de diciembre, señala que Cloudflare no respondió de inmediato cuando le pidió datos más detallados sobre el crecimiento de los ataques. El 3.000 % es una cifra de la empresa sobre su propio servicio, no una medición independiente del total de ataques en internet.

## Cómo fue un ataque real, fase por fase

Cloudflare publicó un caso anonimizado de un compromiso reciente. Vale la pena leerlo porque cada fase corresponde a un descuido común.

| Fase | Duración | Qué hizo el atacante | Resultado |
| --- | --- | --- | --- |
| 1. La puerta principal | 3,5 horas | Probó inyección SQL, más de 110 variantes de `/.env`, `/.git/config`, mapas de código fuente y unas 100 rutas de depuración, con un user agent llamado literalmente «recon» | Todo devolvió 404. El perímetro aguantó |
| 2. Las vistas previas | 6 horas | Cada pull request tenía una URL pública numerada en orden (`pr-1`, `pr-2`...). Probó 3.000 números y respondieron 800 | Descargó más de 4.200 reportes de pruebas comprimidos (unos 200 MB) y documentación interna |
| 3. El gemelo sin protección | 5 horas | El dominio propio también respondía en la dirección por defecto de la plataforma, que no tenía las protecciones | Sacó más de cien sesiones de usuarios sin autenticarse |
| 4. Dentro de la cuenta | 10 horas | Volvió con un token de API válido. Chocó con límites de peticiones, pero nadie le quitó el acceso | Pasó 10 horas probando usuarios, contraseñas y tokens |

El informe también muestra la velocidad con la que un agente se adapta:

- **En 5 segundos**, después de que lo bloquearan por identificarse como `Python-urllib`, volvió a la misma ruta diciendo ser Chrome, y pasó.
- **En 22 minutos**, desde 35 IP de Tor que rotaban, ajustó una petición contra un endpoint de cambio de contraseña leyendo las respuestas del servidor: 415 (formato equivocado), 400 (estructura equivocada) y 500 (el backend ejecutó el código y falló). Cada error le dijo qué corregir.

Hay dos casos más. En uno, un solo **token de solo lectura** sacó más de 28 GB en unas 10 horas, y según Cloudflare habría ido más rápido sin un límite de peticiones. En otro, el agente encadenó un token CSRF de un endpoint viejo, un flujo de login a medio completar y un endpoint antiguo de facturas con identificadores consecutivos, y descargó **7.156 documentos en 24 horas**.

## Qué recomienda Cloudflare

Parte de las recomendaciones son productos propios, como un WAF autónomo en beta cerrada para clientes Enterprise. Lo útil para cualquiera, use o no Cloudflare:

- **Inventario completo** de dominios, subdominios, endpoints de API y servidores expuestos, incluidos los olvidados y los que alguien montó sin avisar.
- **Proteger igual producción y lo que no es producción.** Varios clientes pidieron ayuda por ataques a dominios que olvidaron poner detrás de su protección.
- **Reglas en modo bloqueo, no solo registro.** Un registro sirve para investigar después, no para frenar el robo mientras pasa.
- **Autenticar antes de que la petición llegue a la aplicación** en paneles de administración, herramientas internas y staging, y cerrar el acceso directo al servidor de origen para que nadie se salte esa capa.
- **Limitar peticiones por token, clave de API o sesión**, no solo por IP. Con proxies y Tor, el límite por IP no frena a un agente, y no hace nada contra una credencial robada que pide a ritmo constante.

## Cómo comprobarlo en tu proyecto

Esto es análisis aplicado al stack de la portada, no una auditoría completa, pero cubre los descuidos del caso de Cloudflare.

### 1. Haz el inventario que haría el atacante

Los certificados TLS quedan en registros públicos de transparencia, así que cualquiera puede listar tus subdominios. Hazlo tú primero:

```bash
curl -s "https://crt.sh/?q=%25.tudominio.com&output=json" | jq -r '.[].name_value' | sort -u
```

Si aparece `staging.`, `dev.`, `test.`, `qa.` o algo que nadie recuerda, revisa si sigue vivo y quién lo mantiene.

### 2. Comprueba que staging no responde a cualquiera

```bash
curl -sI https://staging.tudominio.com/
curl -sI https://staging.tudominio.com/.env
curl -sI https://staging.tudominio.com/.git/config
```

Lo ideal es que la primera ya pida autenticación (401) o que el sitio solo responda desde la VPN o las IP de tu equipo. Si `.env` o `.git/config` devuelven 200, tienes un problema serio hoy.

### 3. Apaga los errores detallados fuera de tu máquina

La documentación de Laravel advierte que `APP_DEBUG` debe estar en `false` en producción, porque si no expones valores sensibles de configuración. Con lo que describe Cloudflare, aplica también a staging si es accesible desde internet. Revísalo en el servidor con:

```bash
php artisan about --only=environment
```

En Node.js, lo mismo: que los errores no devuelvan trazas al cliente.

### 4. Busca el gemelo sin protección

Si usas un CDN o un proxy delante de tu servidor, pide la página directo a la IP del origen:

```bash
curl -sI -H "Host: tudominio.com" http://IP_DEL_SERVIDOR/
```

Si responde tu aplicación, cualquiera se salta el proxy. Lo mismo con las direcciones por defecto de las plataformas de despliegue: si tu app también vive en un subdominio de la plataforma, revisa si tiene las mismas protecciones que tu dominio.

### 5. Limita por usuario y frena la enumeración

En Laravel, el limitador de la documentación ya cuenta por usuario autenticado y usa la IP solo para invitados:

```php
RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});
```

Contra la enumeración de IDs consecutivos (las facturas del caso, las URLs `pr-1`, `pr-2`...), la documentación de Laravel 12 muestra un limitador que cuenta solo las respuestas 404 con el método `after`:

```php
RateLimiter::for('resource-not-found', function (Request $request) {
    return Limit::perMinute(10)
        ->by($request->user()?->id ?: $request->ip())
        ->after(function (Response $response) {
            return $response->status() === 404;
        });
});
```

En Nginx, la clave de `limit_req_zone` puede ser cualquier variable, incluida una cabecera como `$http_authorization`. Ojo: según la documentación, las peticiones con la clave vacía no se cuentan, así que combínala con una zona por IP para las peticiones sin token.

## Qué cambia en un caso típico de aquí

Piensa en una pyme con su sitio en Laravel y una copia en `pruebas.tudominio.com` para mostrarle avances al cliente, con la base de datos real y `APP_DEBUG=true` porque «es solo pruebas». Antes dependía de que alguien la encontrara por casualidad. Con lo que describe Cloudflare, un agente la encuentra y aprovecha cada error en horas.

Por eso el criterio cambia: si un entorno tiene datos reales o credenciales reales, trátalo como producción, o no lo dejes en internet. Si en Colombia ese entorno guarda datos personales de clientes, la obligación de protegerlos bajo la Ley 1581 no distingue entre producción y pruebas. Y si un token se usa de forma anormal, revócalo automáticamente: en el caso de Cloudflare, el atacante estuvo 10 horas dentro sin que nadie lo sacara.

## En resumen

1. Cloudflare reporta 3.000 % más llamadas de respuesta a incidentes desde el 1 de diciembre, por ataques con agentes de IA.
2. Los atacantes empiezan por staging, pruebas, QA y vistas previas, que tienen datos reales y menos protección.
3. Haz el inventario de tus subdominios hoy, con los registros de certificados.
4. Pon staging detrás de autenticación o de una lista de IP y apaga `APP_DEBUG` fuera de tu máquina.
5. Verifica que no se pueda llegar a tu servidor saltándose el proxy o por la dirección por defecto de la plataforma.
6. Limita peticiones por usuario o token, frena los 404 repetidos y revoca los tokens que se usen de forma anormal.
