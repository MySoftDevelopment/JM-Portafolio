---
titulo: 'Hackeo a Redis: entraron a su CI por GitHub Actions y cambió la clave de firma de sus paquetes. Qué hacer'
descripcion: 'Un atacante usó tokens robados de GitHub en el CI de Redis. Ningún paquete fue alterado, pero si instalas desde packages.redis.io debes cambiar la clave de firma.'
fecha: 2026-12-20
categoria: ciberataques
michi: paquete
etiquetas: ['Redis', 'GitHub Actions', 'Cadena de suministro', 'CI/CD', 'APT', 'Debian', 'Claves de firma']
formato: carrusel
resumen:
    - 'Redis confirmó que un atacante entró a sus sistemas de desarrollo y usó **tokens robados de GitHub** para correr código en su CI.'
    - 'Expuso credenciales internas y se llevó 8,4 MB de copias de seguridad de 26 bases de datos de clientes de nivel básico.'
    - 'Tras revisar todo, Redis dice que **ningún paquete ni imagen** fue modificado: no hay que reinstalar ni volver a versiones anteriores.'
    - 'La excepción: si instalas Redis desde packages.redis.io, borra la clave vieja y configura la **nueva clave de firma**.'
    - 'Si tu Redis viene del repositorio de Debian, la clave nueva no te toca. Sí revisa los Dockerfiles y scripts que descargan la clave vieja.'
fuentes:
    - titulo: 'Redis: Security Incident: Update on Redis development systems and software releases (16 y 17 dic 2026)'
      url: 'https://redis.io/blog/security-incident-redis-development-systems-122026/'
    - titulo: 'Redis Docs: Install Redis Open Source on Linux with APT (sección «Signing key change»)'
      url: 'https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/apt/'
    - titulo: 'Redis Docs: Install Redis Open Source on Linux with RPM (sección «Signing key change»)'
      url: 'https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/rpm/'
---

El 16 de diciembre Redis publicó el informe de un ataque a sus sistemas de desarrollo y publicación de software. Un atacante usó tokens de GitHub comprometidos para meter flujos de trabajo maliciosos en repositorios de la empresa, ejecutar código en sus máquinas de compilación y pruebas, y leer credenciales. El 17 de diciembre Redis cerró la revisión de sus versiones publicadas y concluyó que el atacante no modificó, reemplazó ni publicó ningún software.

Aun así, hay una tarea concreta para mucha gente: Redis cambió la clave con la que firma los paquetes de packages.redis.io. Si instalas Redis desde ahí, el próximo `apt-get update` va a fallar hasta que configures la clave nueva.

## Qué pasó, según Redis

Esta es la cronología que publicó la empresa:

| Fecha | Qué hizo el atacante | Qué hizo Redis |
| --- | --- | --- |
| 13 dic | Entró a un servicio que Redis usa para gestionar resultados de pruebas. Más tarde, con una clave de acceso comprometida, leyó credenciales guardadas. | |
| 14 dic | Con tokens de GitHub comprometidos añadió flujos de trabajo maliciosos a repositorios públicos e internos, y usó GitHub Actions para correr código no autorizado en los sistemas de compilación y prueba. | Revocó los tokens de GitHub ese mismo día. |
| 14 dic | Los flujos que se ejecutaron en repositorios internos expusieron credenciales en la salida de los trabajos y, en algunos casos, las escribieron en archivos. | Aisló los sistemas afectados, desactivó la clave usada para entrar al almacenamiento de copias y, para el 15 de diciembre, tenía GitHub Actions apagado en 208 repositorios. |
| 16 dic | | Publicó el informe, reemplazó la clave de firma de paquetes y volvió a firmar los repositorios APT y RPM. |
| 17 dic | | Terminó la revisión de las versiones publicadas: no encontró software alterado. |

En nueve repositorios públicos, entre ellos los de Redis Search, RedisJSON y Redis Time Series, aparecieron flujos de trabajo diseñados para sacar credenciales por los registros de los trabajos o por archivos subidos a ramas temporales. Según Redis, esos flujos nunca se ejecutaron: GitHub los dejó esperando aprobación y nadie los aprobó.

Redis también reemplazó tres claves de GitHub Apps que usa para publicar versiones de Redis JSON, Redis Time Series y Redis Bloom. Las nuevas versiones de Redis están en pausa mientras reconstruye sus sistemas de publicación con credenciales nuevas.

La empresa no ha dicho cómo consiguió el atacante el acceso inicial al servicio de resultados de pruebas.

## Qué datos se expusieron

- **Copias de seguridad de clientes.** El atacante se llevó 8,4 MB de copias de 26 bases de datos de nivel básico, compradas a través de servicios de terceros y guardadas en almacenamiento gestionado por Redis. La empresa dice que la exposición no llega a ningún otro nivel y que contactó directamente a los dueños de esas 26 bases.
- **Credenciales internas.** Las que pasaban por los trabajos de CI. Redis dice que identificó cuáles eran con los registros de auditoría y que mitigó el riesgo; su revisión incluye claves de nube y credenciales de servicios de IA.

Lo que Redis dice que **no** pasó: ningún cambio en Redis Open Source, Redis Software, Redis Cloud, los módulos, las imágenes oficiales de contenedores ni las librerías cliente oficiales. Tampoco se publicó ninguna versión nueva de sus paquetes en npm, PyPI, crates.io ni Maven Central durante el incidente, y no hubo acceso a los sistemas que corren bases de datos de clientes en producción.

## La clave de firma: precaución o compromiso

Aquí los dos textos oficiales usan un tono distinto. El blog dice que la clave se reemplazó «como precaución» porque no encontró cambios no autorizados en el código ni en los paquetes. La página de instalación con APT es más directa: dice que la clave anterior «fue comprometida y está revocada».

Para efectos prácticos da igual: la clave vieja ya no sirve y hay que quitarla. Estos son los datos que publica Redis:

| | Clave anterior (revocada) | Clave nueva para APT |
| --- | --- | --- |
| Huella | `54318FA4052D1E61A6B6F7BB5F4349D6BF53AA0C` | `7D18B3118601AE8E7164060C1DAFBC586C45B649` |
| Se descargaba de | `https://packages.redis.io/gpg` | `https://packages.redis.io/keys/deb` |

Redis ahora usa claves separadas para APT y RPM, y genera las firmas en AWS KMS, de modo que las claves privadas ya no pasan por GitHub Actions.

## Cómo comprobar si te afecta

Lo primero es saber de dónde sale tu Redis. La clave nueva solo importa si instalas desde packages.redis.io.

### 1. En un servidor Debian o Ubuntu

Busca si tienes configurado el repositorio de Redis:

```bash
grep -rn "packages.redis.io" /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

Si no sale nada y tu Redis lo instalaste con el paquete de la distribución, la clave de Redis no aplica: esos paquetes los firma Debian o Ubuntu, no Redis. Si sí aparece, busca los archivos que guardan la clave vieja con el bucle que publica Redis en su documentación:

```bash
for f in /usr/share/keyrings/* /etc/apt/keyrings/* /etc/apt/trusted.gpg /etc/apt/trusted.gpg.d/*; do
  gpg --show-keys "$f" 2>/dev/null | grep -q 54318FA4052D1E61A6B6F7BB5F4349D6BF53AA0C && echo "$f"
done
```

Borra cada archivo que imprima, salvo `/etc/apt/trusted.gpg`; para ese, Redis indica `sudo apt-key del 5F4349D6BF53AA0C`. Después instala la clave nueva:

```bash
curl -fsSL https://packages.redis.io/keys/deb | sudo gpg --dearmor --yes -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update
```

Puedes confirmar la huella con `gpg --show-keys /usr/share/keyrings/redis-archive-keyring.gpg`. Redis aclara que quitar la clave no desinstala ni detiene el Redis que ya tienes corriendo.

Si no haces el cambio, `apt-get update` muestra un error `NO_PUBKEY 1DAFBC586C45B649` en Debian 12 o anterior y en Ubuntu, o un mensaje de que falta la clave `7D18B3118601AE8E7164060C1DAFBC586C45B649` en Debian 13. En ambos casos el repositorio queda marcado como no firmado.

### 2. En Rocky Linux o AlmaLinux

Redis indica quitar la clave importada con `sudo rpm -e gpg-pubkey-bf53aa0c` y, si la guardaste en disco, borrar `/etc/pki/rpm-gpg/redis-archive-keyring.gpg`. Luego se repite la instalación del repositorio según su documentación de RPM.

### 3. En Dockerfiles, scripts y CI

Aquí está la trampa más probable: una imagen o un script de aprovisionamiento que descarga la clave de la URL vieja. Búscala en tu proyecto:

```bash
grep -rn "packages.redis.io/gpg" .
```

Redis pide reemplazar `https://packages.redis.io/gpg` por `https://packages.redis.io/keys/deb`. Al momento de escribir esta entrada, la URL vieja responde con un error 403, así que cualquier compilación que dependa de ella ya está fallando o fallará en el próximo intento.

## Qué cambia en un caso típico

Un proyecto Laravel en un VPS con Debian y Nginx suele usar Redis para caché, colas o sesiones. Si lo instalaste con `apt install redis-server` desde los repositorios de Debian, este incidente no te pide nada. Si seguiste la guía oficial de Redis para tener una versión más reciente, tienes que hacer el cambio de clave antes de tu próxima actualización. Si corres Redis con la imagen oficial de Docker Hub, Redis dice que revisó la actividad de sus organizaciones ahí (redis y redislabs) y no encontró rastro del atacante.

Las librerías de PHP o Node que usas para conectarte no se distribuyen por packages.redis.io, así que la clave tampoco las afecta.

Si tienes una base de nivel básico de Redis Cloud comprada por un tercero, revisa tu correo: Redis dice que ya contactó a los 26 dueños afectados.

## Qué lección deja para quien desarrolla

Este análisis es propio, a partir de lo que Redis publicó.

El patrón se repite. En [el gusano testmetest](/blog/testmetest-gusano-npm-github/) y en [el hackeo a 1Password](/blog/1password-hackeo-github-datos-clientes/) la puerta también fue GitHub. Aquí el atacante no necesitó tocar el código de Redis: le bastó con correr flujos de trabajo en repositorios donde había secretos. Y en los repositorios públicos lo frenó algo sencillo: los flujos nuevos quedaron esperando aprobación.

Si tu equipo publica paquetes, imágenes o despliegues desde GitHub Actions, revisa tres cosas:

- **Qué secretos ve cada trabajo.** Un flujo malicioso puede imprimir cualquier variable a la que tenga acceso. Limita los secretos a los entornos y ramas que de verdad los necesitan.
- **Dónde vive la clave de firma.** Redis la sacó de GitHub Actions y la llevó a un servicio de gestión de claves. Si firmas en el mismo runner que corre las pruebas, quien tome el runner toma la clave.
- **Quién puede aprobar ejecuciones.** Que un flujo nuevo necesite aprobación antes de correr fue la diferencia en los repositorios públicos de Redis.

## Resumen en pasos

1. Revisa si tu servidor usa `packages.redis.io` con el `grep` de arriba. Si no, no tienes que cambiar la clave.
2. Si lo usa, borra la clave vieja (`5F4349D6BF53AA0C`) e instala la nueva desde `https://packages.redis.io/keys/deb` antes de actualizar.
3. Busca `packages.redis.io/gpg` en tus Dockerfiles, scripts y CI y cámbialo por la URL nueva.
4. No reinstales ni vuelvas a versiones anteriores: Redis dice que ningún paquete fue alterado.
5. Si tienes una base de nivel básico en Redis Cloud comprada por un tercero, revisa si Redis te contactó.
6. Revisa qué secretos ven tus flujos de GitHub Actions y dónde firmas lo que publicas.
