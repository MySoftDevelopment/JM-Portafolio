---
titulo: 'Laravel: falla alta en la validación multiple_of y gt permite tumbar tu app, actualiza a 12.74.0 o 13.44.1'
descripcion: 'Un número en notación científica puede agotar la memoria de PHP en reglas de validación de Laravel. Cómo saber si te afecta, qué actualizar y qué hacer en Laravel 11.'
fecha: 2026-11-30
categoria: seguridad
michi: bicho
etiquetas: ['Laravel', 'PHP', 'GHSA-c25c-x5r7-2v5m', 'Validación', 'Denegación de servicio']
formato: carrusel
resumen:
    - 'Laravel publicó un aviso de severidad **alta** en sus reglas de validación: un número con un exponente enorme puede agotar la memoria de PHP.'
    - 'Afecta a [multiple_of](múltiplo de) y a [gt, gte, lt y lte](las comparaciones) cuando comparan contra otro campo. En un formulario público no hace falta cuenta.'
    - 'La corrección está en Laravel **[12.74.0](doce punto setenta y cuatro)** y **[13.44.1](trece punto cuarenta y cuatro punto uno)**. Actualiza con Composer.'
    - 'Laravel 11 ya no recibe parches de seguridad y su última versión no trae el arreglo. Ahí toca acotar el campo con **min y max** antes de la regla.'
    - 'Busca esas reglas en tu código y confirma la versión que quedó en producción, no solo en tu equipo.'
fuentes:
    - titulo: 'GHSA-c25c-x5r7-2v5m: Numeric validation can exhaust resources via extreme exponent input (laravel/framework)'
      url: 'https://github.com/laravel/framework/security/advisories/GHSA-c25c-x5r7-2v5m'
    - titulo: 'laravel/framework #62589: [12.x] Normalize numeric input consistently in validation rules'
      url: 'https://github.com/laravel/framework/pull/62589'
    - titulo: 'laravel/framework #62590: [13.x] Normalize numeric input consistently in validation rules'
      url: 'https://github.com/laravel/framework/pull/62590'
    - titulo: 'Notas de la versión v12.74.0 de laravel/framework'
      url: 'https://github.com/laravel/framework/releases/tag/v12.74.0'
    - titulo: 'Cambios entre v11.57.1 y v11.57.2 de laravel/framework'
      url: 'https://github.com/laravel/framework/compare/v11.57.1...v11.57.2'
    - titulo: 'Laravel 13.x: notas de la versión y política de soporte'
      url: 'https://laravel.com/docs/13.x/releases'
    - titulo: 'Laravel 13.x: documentación de validación (bail, multiple_of, gt, lt)'
      url: 'https://laravel.com/docs/13.x/validation'
---

El 25 de noviembre Laravel publicó el aviso de seguridad **GHSA-c25c-x5r7-2v5m**, de severidad **alta** (CVSS 3.1: 7.5). Algunas reglas de validación del framework procesan números en notación científica sin poner límite al exponente. Basta con enviar un valor con un exponente gigantesco para que PHP consuma memoria y CPU hasta quedarse sin recursos. El ataque no requiere cuenta ni interacción de nadie: solo un formulario o un endpoint de API que use esas reglas.

El arreglo salió el 24 de noviembre en **laravel/framework 12.74.0 y 13.44.1**, un día antes del aviso. Al momento de escribir, el aviso no tiene un CVE asignado.

## Qué está roto

Laravel usa aritmética de precisión arbitraria (la librería brick/math) para comparar números en la validación. Eso evita errores de redondeo, pero tiene un costo: si alguien envía un valor en notación científica con un exponente de millones, expandir ese número exige una cantidad de memoria y de cálculo desproporcionada.

El framework ya tenía una protección para esto: un método interno, `ensureExponentWithinAllowedRange`, que por defecto rechaza exponentes mayores que 1000 o menores que -1000. Las reglas `min`, `max`, `between` y `size` pasaban por ese filtro. Las reglas afectadas no:

| Regla | ¿Afectada? |
| --- | --- |
| `multiple_of` | Sí |
| `gt`, `gte`, `lt`, `lte` comparando contra **otro campo** (por ejemplo, `gt:precio_minimo`) | Sí |
| `gt`, `gte`, `lt`, `lte` comparando contra un **número fijo** (por ejemplo, `gt:10`) | No |
| `min`, `max`, `between`, `size` | No |

El código lo confirma: en la versión 13.43.0, `validateMultipleOf` y la comparación entre campos de `validateGt` pasan el valor directo a brick/math. En las versiones corregidas, ambos pasan antes por `ensureExponentWithinAllowedRange`. Los PR del arreglo (#62589 para la rama 12 y #62590 para la 13) aplican el mismo tratamiento al cast `decimal:N` de Eloquent, según su descripción.

Un detalle importante: la regla `numeric` **no protege**. Un número en notación científica es numérico para PHP, así que pasa esa regla sin problema y llega intacto a `multiple_of`.

## A quién afecta

Según el aviso, tu aplicación está expuesta si se cumplen estas condiciones:

1. Usas `laravel/framework` **anterior a 12.74.0**, o de la rama 13 **anterior a 13.44.1**.
2. Validas algún campo que llega del usuario con `multiple_of`, o con `gt`, `gte`, `lt` o `lte` contra otro campo.
3. Antes de esa regla no hay otra que acote el valor (como `min`, `max` o `between`) junto con `bail`.

El impacto es solo de **disponibilidad**: el aviso no menciona lectura ni modificación de datos. Pero en un servidor pequeño, que la aplicación deje de responder es suficiente problema.

| Rama | Versión corregida | Publicada | Soporte de seguridad |
| --- | --- | --- | --- |
| Laravel 13 | 13.44.1 | 24 de noviembre de 2026 | Hasta el 17 de marzo de 2028 |
| Laravel 12 | 12.74.0 | 24 de noviembre de 2026 | Hasta el 24 de febrero de 2027 |
| Laravel 11 | Sin corrección | — | Terminó el 12 de marzo de 2026 |
| Laravel 10 o anterior | Sin corrección | — | Terminado |

## Cómo comprobarlo en tu proyecto

### 1. Mira la versión instalada

Desde la raíz del proyecto:

```bash
composer show laravel/framework
```

Si estás en hosting compartido sin terminal, abre el `composer.lock` desde el administrador de archivos y busca `"name": "laravel/framework"`: la versión está en la línea siguiente.

### 2. Busca las reglas afectadas

```bash
grep -rnE "multiple_of|\b(gt|gte|lt|lte):" app/ routes/
```

Revisa cada resultado. Los que comparan contra un número fijo (`gt:0`, `lte:100`) no están afectados. Fíjate en los que comparan contra el nombre de otro campo y en todos los `multiple_of`. Si usas Form Requests, la mayoría de reglas estará en `app/Http/Requests`, que ya cubre la búsqueda.

### 3. No te confíes solo de composer audit

`composer audit` consulta la base de avisos de Packagist. El 30 de noviembre, el aviso GHSA-c25c-x5r7-2v5m todavía no aparecía en esa base para `laravel/framework`. Así que, por ahora, que `composer audit` no muestre nada no significa que estés protegido: compara tu versión con la tabla de arriba.

## Qué hacer

### Si estás en Laravel 12 o 13

Actualiza el framework:

```bash
composer update laravel/framework
```

Debes quedar en **12.74.0 o superior**, o en **13.44.1 o superior**. Son versiones menores dentro de la misma rama, así que no deberían traer cambios que rompan. Los PR del arreglo indican que los valores numéricos normales dan el mismo resultado que antes. Despliega y confirma la versión en el servidor, no solo en tu equipo.

### Si estás en Laravel 11 o anterior

Laravel 11 dejó de recibir parches de seguridad el 12 de marzo de 2026. Su versión más reciente, 11.57.2, salió el mismo 24 de noviembre, pero su lista de cambios **no incluye este arreglo**: `multiple_of` sigue sin filtrar el exponente.

Mientras planeas la migración, aplica la alternativa que propone el aviso: acota el valor con `min` y `max` antes de la regla afectada y agrega `bail` para que la validación se detenga en la primera falla.

```php
$request->validate([
    // Antes: vulnerable si el campo llega con un exponente gigante
    // 'cantidad' => 'required|numeric|multiple_of:5',

    // Después: min y max rechazan el valor antes de llegar a multiple_of
    'cantidad' => 'bail|required|numeric|min:5|max:10000|multiple_of:5',
]);
```

El orden importa: `bail` hace que Laravel deje de evaluar las reglas del campo en cuanto una falla, y las reglas se evalúan en el orden en que las escribes. Como `min` y `max` sí aplican el filtro de exponente, el valor malicioso se rechaza ahí y nunca llega a `multiple_of`. Lo mismo aplica para un `gt:otro_campo`: pon un `min` y un `max` razonables antes.

En Laravel 10 el truco también frena el cálculo costoso, pero en el código de esa rama `min` no captura la excepción del filtro, así que el usuario recibiría un error 500 en lugar de un mensaje de validación. Es otra razón para no quedarse ahí.

## Qué cambia en un caso típico

Esto es análisis, no parte del aviso.

Piensa en un sitio de pedidos de una pyme: Laravel en un VPS pequeño o en hosting compartido, con un formulario público donde el cliente indica la cantidad y la regla `multiple_of:6` obliga a pedir cajas completas. Es un uso legítimo y común de esa regla, y el formulario está abierto a cualquiera.

Ahí el riesgo es concreto. PHP-FPM atiende las peticiones con un número limitado de procesos, y en un servidor modesto suelen ser pocos. Si cada petición maliciosa deja un proceso ocupado hasta chocar con `memory_limit` o con el tiempo máximo de ejecución, no hace falta un ataque masivo para dejar sin procesos libres al resto de usuarios. El aviso menciona que un `memory_limit` bajo hace que PHP falle antes, pero aclara que eso no es una solución.

Por eso, además de actualizar, conviene que los formularios y endpoints públicos tengan límite de peticiones. Laravel lo trae incluido con el middleware `throttle`. No evita la falla, pero reduce cuántas peticiones puede mandar una misma fuente. Revisa qué rutas públicas lo tienen y cuáles no.

Y una regla práctica que sirve más allá de este aviso: **todo campo numérico que llega del usuario debería tener un mínimo y un máximo**. Ningún pedido real tiene una cantidad de mil cifras. Acotar el rango no solo te protege de fallas como esta, también evita datos absurdos en tu base de datos.

Si en octubre aplicaste el arreglo de [TokenGuard en Laravel](/blog/laravel-tokenguard-cve-2026-114509/), ya sabes que mantenerse en la última versión menor es lo que más protege. Y si actualizaste PHP por las [fallas de PHP-FPM de noviembre](/blog/php-8-5-13-fallas-criticas-php-fpm-actualiza/), aprovecha la misma ventana de mantenimiento.

## En resumen

1. Revisa tu versión con `composer show laravel/framework`.
2. Actualiza a 12.74.0 o 13.44.1, o superior, y confirma la versión en producción.
3. Busca `multiple_of` y las comparaciones `gt`, `gte`, `lt` y `lte` contra otros campos.
4. Si estás en Laravel 11 o anterior, pon `bail`, `min` y `max` antes de esas reglas y planea la migración.
5. No dependas de `composer audit` para este aviso: todavía no lo reporta.
