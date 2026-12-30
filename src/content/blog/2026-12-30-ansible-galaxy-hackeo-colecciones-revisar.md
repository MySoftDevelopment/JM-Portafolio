---
titulo: 'Hackeo a Ansible Galaxy: el registro estuvo comprometido desde el 7 de diciembre. Qué revisar en tu servidor'
descripcion: 'Un atacante ejecutó código en Ansible Galaxy y se llevó tokens y claves de AWS. El sitio sigue caído. Cómo revisar las colecciones que bajaste desde el 7 de diciembre.'
fecha: 2026-12-30
categoria: ciberataques
michi: paquete
etiquetas: ['Ansible', 'Ansible Galaxy', 'Red Hat', 'Cadena de suministro', 'GitHub', 'DevOps']
formato: carrusel
resumen:
    - 'Ansible Galaxy, el registro oficial de colecciones de Ansible, está **fuera de línea** desde el 26 de diciembre por un incidente de seguridad.'
    - 'Según Lava, la firma que lo descubrió, el atacante entró el 7 de diciembre subiendo colecciones que ejecutaban código en los servidores del registro.'
    - 'Se expusieron tokens de Galaxy y de GitHub, credenciales de administrador y una clave de AWS. Nadie ha confirmado que se haya alterado una colección.'
    - 'Si iniciaste sesión en Galaxy con GitHub, revoca la app **Ansible Galaxy** en tu cuenta y cambia los tokens que uses para publicar.'
    - 'Haz inventario de lo que bajaste desde el 7 de diciembre y compáralo con una copia de confianza. No vuelvas a descargar hasta que Red Hat diga qué versiones se afectaron.'
fuentes:
    - titulo: 'Ansible Community Forum: galaxy.ansible.com currently down (aviso del equipo de la comunidad, 26 al 29 de diciembre de 2026)'
      url: 'https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041'
    - titulo: 'Lava: Lava Uncovers Breach of Ansible''s Official Registry (28 de diciembre de 2026)'
      url: 'https://lava.security/blog/ansible-galaxy-compromise'
    - titulo: 'Lava: Ansible Galaxy Registry Breach, Full Technical Details (29 de diciembre de 2026)'
      url: 'https://lava.security/blog/ansible-galaxy-zero-day-breach'
    - titulo: 'StepSecurity: Ansible Galaxy compromise, what we verified and how to check exposure'
      url: 'https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure'
    - titulo: 'BleepingComputer: Red Hat takes Ansible Galaxy offline following security breach'
      url: 'https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/'
    - titulo: 'Ansible Docs: Verifying collections'
      url: 'https://docs.ansible.com/ansible/latest/collections_guide/collections_verifying.html'
    - titulo: 'GitHub: galaxy-importer, configuración (RUN_ANSIBLE_DOC)'
      url: 'https://github.com/ansible/galaxy-importer#configuration'
    - titulo: 'GitHub Docs: Reviewing your authorized OAuth apps'
      url: 'https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps'
---

Ansible Galaxy, el registro público donde la comunidad de Ansible comparte colecciones y roles para automatizar servidores, está fuera de línea desde el sábado 26 de diciembre. El equipo de la comunidad confirmó el 28 que se trata de un incidente de seguridad. Según Lava, la firma que lo descubrió, el atacante llevaba adentro desde el 7 de diciembre: casi tres semanas en las que Galaxy siguió sirviendo descargas con normalidad.

Si administras servidores con Ansible, aunque sea un VPS con un par de playbooks, esto te toca: de Galaxy salen colecciones como `community.general` o `ansible.posix`.

## Qué pasó

### Lo que confirmó el equipo de Ansible

El único comunicado oficial está en el foro de la comunidad de Ansible, publicado por un miembro del equipo de comunidad:

- El 26 de diciembre a las 16:25 UTC el sitio salió de línea. El aviso inicial hablaba de «mantenimiento».
- El 28 de diciembre lo corrigió: es un incidente de seguridad. Sacaron el sitio de línea, rotaron credenciales e invalidaron todas las sesiones. Seguirá apagado mientras dura la investigación, sin fecha de regreso.

Red Hat, que respalda el proyecto, no ha publicado la causa ni el alcance. Al 29 de diciembre seguía sin decir si alguna colección fue modificada.

### Lo que reconstruyó Lava

Lava publicó dos informes, el 28 y el 29 de diciembre. Sus cifras salen de su propia reconstrucción, no de Red Hat:

- El 7 de diciembre, en cuestión de minutos, el atacante subió **seis colecciones** en 14 versiones, con nombres como `exfilpoc` y `exfilprobe`.
- Cada vez que alguien sube una colección, el importador de Galaxy ejecuta `ansible-doc` para extraer la documentación de los módulos. Esa documentación puede apuntar a «fragmentos» que son archivos Python de la misma colección. Al leerlos, el importador ejecutaba el código del atacante.
- El importador corría con **credenciales de producción y sin aislamiento**, y además copiaba la salida de errores en un registro de importación público. Así el atacante leía el resultado sin necesitar un servidor propio.
- Lava reportó el hallazgo a Red Hat el 26 de diciembre, el mismo día en que Galaxy salió de línea.

Según Lava, quedaron expuestos 31 tokens de API de Galaxy, 62 tokens de usuarios de GitHub, credenciales de administrador de Galaxy, los hashes de contraseña de cuatro administradores, la contraseña de la base de datos de producción, un par de claves de AWS, el secreto de la app OAuth de Galaxy en GitHub, la clave secreta de Django y la contraseña de Redis. Lava dice que los intentos de crear claves nuevas de AWS fueron rechazados.

El 27 de diciembre Red Hat subió al repositorio público `galaxy_ng` un cambio que apaga `ansible-doc` en el importador de su Automation Hub alojado, según documentaron Lava y StepSecurity.

## Por qué preocupa: el riesgo de cadena de suministro

Que se filtren tokens es grave, pero lo delicado es otra cosa. Según Lava, un administrador de Galaxy puede publicar en cualquier espacio de nombres. Con eso, un atacante podría subir una versión maliciosa de una colección popular a nombre de su autor legítimo.

Hay dos agravantes:

- **Fijar la versión no basta.** Un miembro del comité directivo de Ansible confirmó en el foro que, desde al menos mayo de este año, Galaxy permite volver a subir una versión que ya existe y reemplazarla. Lava añade que quien cambie el archivo y su checksum en Galaxy pasa la verificación en línea de Ansible, porque compara contra la copia del propio Galaxy.
- **El volumen.** Según los contadores de Galaxy citados por Lava, en diciembre `community.general` tuvo unos 299 millones de descargas, `ansible.posix` 164 millones y `amazon.aws` 99 millones.

### Lo que se sabe y lo que no

| Pregunta | Estado al 29 de diciembre |
| --- | --- |
| Cómo entró | Ejecución de código en el importador vía `ansible-doc`, según Lava; Red Hat no lo ha confirmado |
| Colecciones alteradas | No confirmado por nadie |
| Paquete `ansible` de PyPI | No afectado: sus últimas versiones son del 1 de diciembre, según StepSecurity |
| Fecha de regreso de Galaxy | Sin fecha |

La firma StepSecurity revisó por su cuenta las 1.026 versiones publicadas entre el 7 y el 26 de diciembre y no encontró modificaciones maliciosas en lo que pudo comprobar, aunque nueve archivos reemplazados no se pudieron recuperar. Es el análisis de un tercero, no una confirmación de Red Hat.

## Cómo comprobar si te afecta

Esta sección es aporte propio a partir de la documentación de Ansible, de GitHub y de las recomendaciones de Lava y StepSecurity.

### 1. Revoca la app de GitHub y cambia tus tokens

En GitHub, ve a tu foto de perfil, **Settings**, sección **Integrations**, **Applications**, pestaña **Authorized OAuth Apps**. Busca **Ansible Galaxy** y, en el menú de tres puntos, elige **Revoke**. Aplica aunque hayas entrado una sola vez. Si publicas colecciones, rota también tu token de API de Galaxy, incluido el que guardes como secreto en tu CI.

### 2. Haz inventario de lo que tienes instalado

Ansible guarda junto a cada colección bajada de Galaxy un archivo `GALAXY.yml` con su versión y su URL de descarga. Para listarlas:

```bash
ansible-galaxy collection list --format json > instaladas.json
find ~/.ansible/collections /usr/share/ansible/collections \
  -path '*.info/GALAXY.yml' -exec grep -H -E 'download_url|version' {} \;
```

Para ver cuáles se instalaron o reinstalaron desde el 7 de diciembre, filtra por fecha de modificación:

```bash
find ~/.ansible/collections /usr/share/ansible/collections \
  -name '*.info' -newermt 2026-12-07
```

Repite esto en cada máquina de control, imagen de contenedor y caché de CI.

### 3. Compara contra una copia de confianza

Con Galaxy caído, `ansible-galaxy collection verify` no tiene contra qué comparar en línea. Y, según StepSecurity, la opción `--offline` solo revisa los archivos instalados contra los datos que trajo el propio paquete, que un atacante habría cambiado también. Compara con algo externo: el archivo original si lo guardaste, la etiqueta de Git del proyecto o una compilación anterior al 7 de diciembre. Según Lava, un hash distinto no prueba nada malicioso, pero una diferencia sin explicación debe tratarse como compromiso.

### 4. No borres evidencia ni vuelvas a descargar

Conserva cachés de CI, repositorios internos (Nexus, Artifactory) y registros de compilación. StepSecurity recomienda no volver a bajar nada de Galaxy cuando regrese, hasta que Red Hat publique qué versiones se afectaron.

### 5. Si tienes tu propio Galaxy NG o Private Automation Hub

Lava sostiene que el mismo importador viene en estas versiones autoalojadas. Mientras sale un parche, el importador admite apagar `ansible-doc` en `/etc/galaxy-importer/galaxy-importer.cfg`:

```ini
[galaxy-importer]
RUN_ANSIBLE_DOC = False
```

Revisa también las importaciones desde el 7 de diciembre y rota las credenciales que tengan los workers del importador.

## Qué cambia en un caso típico

Esto es análisis a partir de los hechos anteriores.

Piensa en una pyme que administra tres o cuatro VPS con Debian y Nginx desde un repositorio de playbooks, con un `requirements.yml` que baja `community.general` y `community.mysql`, y un pipeline de GitHub Actions que despliega en cada push. Ese pipeline habrá bajado colecciones de Galaxy muchas veces entre el 7 y el 26 de diciembre, y las ejecutó con acceso SSH a producción.

No hay evidencia de que alguna estuviera alterada. Pero si al comparar aparece una diferencia sin explicación, el alcance no es la colección: son todas las máquinas que esa automatización tocó y todas las credenciales que tenía a mano.

Mientras Galaxy siga caído, en el foro hay quienes instalan desde los repositorios de Git de cada colección; un miembro del comité directivo de Ansible pidió hacerlo con etiquetas de versión, no con la rama principal, e incluir las dependencias. Lo que este caso deja claro: conviene tener un mirror o caché propio de dependencias y no depender de un registro público en cada despliegue.

## El patrón de diciembre

No es el primer golpe del mes al software que se instala en servidores: el 20 de diciembre fue el [CI de Redis y su clave de firma](/blog/redis-hackeo-github-actions-clave-firma-apt/), y el 26, la [puerta trasera en anacron](/blog/anacron-puerta-trasera-debian-ubuntu-cve-2026-159651/). En los tres casos el blanco fue el canal por el que llegan piezas que todos instalan con confianza.

La lección técnica es concreta: un servicio que procesa archivos subidos por cualquiera no debería ejecutar su contenido, ni hacerlo con credenciales de producción, ni mostrar sus errores en público. Si tu aplicación procesa archivos de usuarios, revisa con qué permisos lo hace.

## En resumen

1. Ansible Galaxy está fuera de línea desde el 26 de diciembre por un incidente de seguridad confirmado, sin fecha de regreso.
2. Según Lava, el atacante entró el 7 de diciembre y expuso tokens de Galaxy y GitHub, credenciales de administrador y una clave de AWS.
3. Nadie ha confirmado que se haya alterado una colección, pero era posible y fijar la versión no protege del todo.
4. Si entraste a Galaxy con GitHub, revoca la app Ansible Galaxy y rota tus tokens de publicación.
5. Haz inventario de lo que bajaste desde el 7 de diciembre, compáralo con una copia externa de confianza y conserva la evidencia.
6. No vuelvas a descargar de Galaxy hasta que Red Hat diga qué versiones se afectaron.
