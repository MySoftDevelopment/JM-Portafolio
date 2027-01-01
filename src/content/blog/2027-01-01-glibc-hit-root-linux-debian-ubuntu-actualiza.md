---
titulo: 'glib*hit: una falla de 26 años en glibc da root en Debian, Ubuntu y RHEL. Cómo saber si ya estás parcheado'
descripcion: 'CVE-2026-136270 permite a cualquier usuario local volverse root con su o sudo en casi todo Linux. El parche salió el 8 de diciembre: cómo verificarlo en tu servidor.'
fecha: 2027-01-01
categoria: seguridad
michi: bicho
etiquetas: ['glibc', 'Linux', 'Debian', 'Ubuntu', 'RHEL', 'CVE-2026-136270', 'Escalada de privilegios']
formato: carrusel
resumen:
    - 'Investigadores de Wakefield publicaron los detalles de [glib*hit](glib hit), una falla en glibc que deja a cualquier usuario local volverse **root**. Es la [CVE-2026-136270](esta vulnerabilidad).'
    - 'Lograron root en Debian 11 a 13, Ubuntu de escritorio, RHEL 8 y 9, Fedora, Amazon Linux 2023, openSUSE y Arch, usando programas como su, sudo o passwd.'
    - 'El ataque es **local**: primero hay que tener una cuenta o un acceso al servidor, por ejemplo una web comprometida que corre como www-data.'
    - 'El parche salió el **8 de diciembre**. En Debian 12 la versión corregida de libc6 es la [2.36-9+deb12u15](dos punto treinta y seis, revisión quince).'
    - 'Revisa la versión de libc6 en cada servidor y, si es anterior, actualiza con el gestor de paquetes **hoy**.'
fuentes:
    - titulo: 'Wakefield: A 26-year-old glibc bug gives you root without a password (actualizado el 29 de diciembre de 2026)'
      url: 'https://wakefield.co/research/glibc-local-privilege-escalation'
    - titulo: 'oss-security: The GNU C Library security advisories update for 2026-12-08 (GLIBC-SA-2026-0033)'
      url: 'https://www.openwall.com/lists/oss-security/2026/12/08/8'
    - titulo: 'Debian Security Tracker: CVE-2026-136270'
      url: 'https://security-tracker.debian.org/tracker/CVE-2026-136270'
    - titulo: 'Ubuntu: CVE-2026-136270'
      url: 'https://ubuntu.com/security/CVE-2026-136270'
    - titulo: 'Ubuntu Security Notice USN-9730-1: GNU C Library vulnerabilities'
      url: 'https://ubuntu.com/security/notices/USN-9730-1'
    - titulo: 'BleepingComputer: 26-year-old Linux glibc flaw gives hackers root on most distros (30 de diciembre de 2026)'
      url: 'https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/'
---

El parche existe desde el 8 de diciembre, pero hasta el 29 casi nadie sabía lo grave que era. Ese día la firma de seguridad Wakefield publicó los detalles de **glib\*hit**, una falla en glibc, la librería de C sobre la que corre casi todo Linux, que permite a cualquier usuario sin privilegios volverse root. Lleva el identificador **CVE-2026-136270** y, según los investigadores, el código que la hace posible está ahí desde 1999.

Si administras un VPS con Debian o Ubuntu, aquí ves cómo comprobar en dos minutos si ya tienes la corrección.

## Qué pasó

El aviso oficial de glibc (GLIBC-SA-2026-0033), publicado el 8 de diciembre, lo resume así: la variable de entorno `OUTPUT_CHARSET` no se filtra y llega a los programas que corren con privilegios elevados (los llamados setuid, como `su`, `sudo`, `passwd` o `umount`). Afecta a glibc desde la versión 2.2 hasta la 2.44, con una puntuación **CVSS de 7,8 (alta)**. Para explotarla, el atacante necesita poder ejecutar programas en el equipo, es decir, acceso local.

En palabras simples, según el informe de Wakefield:

- `OUTPUT_CHARSET` sirve para elegir en qué codificación se imprimen los mensajes traducidos de un programa. glibc nunca la bloqueó para programas setuid, aunque sí lo hacía con otras variables parecidas desde 2000.
- Si un usuario pide los mensajes de error en UTF-7, una codificación vieja pensada para correo, el conversor de glibc transforma el carácter que marca el final del texto en letras normales. El mensaje queda «sin final».
- Por dos cambios de 2020 (glibc 2.32 y 2.33), justo después de ese mensaje en memoria quedan datos que escribió el atacante. El programa usa ese texto como formato de `fprintf`, y eso le da al atacante una forma de escribir en la memoria de un proceso que corre como root.

Wakefield dice que consiguió una terminal de root en Debian 12 unas dos horas después de empezar a investigar, antes de que `su` llegara a pedir la contraseña. Según su informe, el trabajo lo hicieron sus agentes, y escribir el exploit les costó «un par de centavos». BleepingComputer reporta que el exploit no se ha publicado.

### Cronología

| Fecha | Qué pasó |
| --- | --- |
| Agosto de 1999 | Llega `OUTPUT_CHARSET` a glibc, sin filtro para programas setuid |
| Julio y septiembre de 2020 | Dos cambios (glibc 2.32 y 2.33) dejan la condición que hace explotable la falla |
| 11 de noviembre de 2026 | Wakefield reporta la falla al equipo de seguridad de glibc |
| 8 de diciembre de 2026 | glibc publica el aviso y el parche; Ubuntu publica USN-9730-1 el mismo día |
| 29 de diciembre de 2026 | Wakefield publica los detalles técnicos y el nombre glib\*hit |

No encontramos reportes de que la falla se esté explotando, y no está en el catálogo KEV de CISA al 1 de enero.

## A quién afecta

Según Wakefield, el ataque funciona cuando se cumplen tres condiciones: el sistema usa glibc, la versión incluye los cambios de 2020 (todas las distribuciones con soporte que probaron los tienen, algunas como adaptación) y hay traducciones instaladas para al menos un idioma. Los escritorios las traen y, según el informe, muchos servidores también.

Estos son los sistemas donde obtuvieron root con la configuración por defecto:

| Sistema | Programa usado | Intentos hasta root (aprox.) |
| --- | --- | --- |
| Debian 12 | `su` | 1 de cada 2 |
| Debian 11 | `chfn` | 1 de cada 9 |
| Debian 13 (con un locale distinto de C) | `su` | 1 de cada 13 |
| Ubuntu 22.04 escritorio | `sudo` | 1 de cada 2 |
| Ubuntu 24.04 y 26.04 escritorio | `su` | 1 de cada 170 a 260, unos segundos |
| RHEL 8 (instalación en inglés) | `su` | 1 de cada 2 |
| RHEL 9 en máquina virtual | `umount` | 1 de cada 1.500, media hora en promedio |

También lo lograron en Ubuntu 20.04 de escritorio, Fedora 45, Amazon Linux 2023, openSUSE Leap 15.6 con `glibc-lang` y Arch. Un intento fallido solo hace que el programa se caiga, así que el atacante repite hasta que le sale.

Según Wakefield, **no** están afectados:

- Alpine y otros sistemas con musl en vez de glibc.
- Las imágenes de servidor y de nube de Ubuntu, salvo que alguien haya instalado un paquete de idioma.
- La mayoría de imágenes de contenedores, porque no traen traducciones. La excepción que encontraron son las imágenes oficiales de Docker de `postgres` y `postgis`: ahí el usuario de la base de datos puede volverse root dentro del contenedor.
- Amazon Linux 2 y CentOS 7, con versiones de glibc demasiado viejas para esta técnica.

## Qué significa en un servidor típico

Esta sección es análisis a partir de los hechos anteriores.

«Local» suena tranquilizador, pero en un servidor web no lo es tanto. El escenario que preocupa es la cadena: alguien aprovecha una falla en tu aplicación, por ejemplo en un plugin de WordPress, un formulario mal validado en Laravel o una vulnerabilidad de PHP como [PHP2Shell](/blog/php2shell-actualiza-php/), y consigue ejecutar comandos como `www-data`. Con eso solo puede tocar lo que toca la web. Con glib\*hit puede pasar a root y quedarse con todo el servidor: otras bases de datos, otros sitios alojados, las llaves SSH y las credenciales que haya en el equipo.

Es el mismo patrón de la [falla del kernel CVE-2026-46300](/blog/kernel-linux-cve-2026-46300-root/) que contamos en octubre: la escalada local es el segundo paso de casi todos los ataques a servidores.

Donde más pesa es en:

- **VPS con varios usuarios o varios sitios**, donde cada proyecto corre con su propio usuario del sistema y la separación entre ellos depende de que nadie pueda volverse root.
- **Servidores de desarrollo o de CI** donde varias personas tienen cuenta.
- **Equipos de escritorio con Linux** de quien desarrolla, que sí traen traducciones por defecto.

Un servidor de Ubuntu instalado desde la imagen de nube sin paquetes de idioma queda fuera según Wakefield, pero eso no es motivo para no actualizar: el mismo paquete corrige otras fallas de glibc publicadas el 8 de diciembre.

## Cómo comprobarlo en tu servidor

### 1. Mira la versión de libc6 que tienes instalada

En Debian y Ubuntu, el paquete que importa es `libc6`. `ldd --version` no sirve para esto, porque muestra la versión de glibc original y no la revisión con el parche de tu distribución. Usa:

```bash
dpkg-query -W -f='${Version}\n' libc6
```

Compara el resultado con la versión corregida de tu sistema:

| Distribución | Versión corregida de libc6 | Aviso |
| --- | --- | --- |
| Debian 13 (trixie) | 2.41-12+deb13u6 | DSA-6693-1 |
| Debian 12 (bookworm) | 2.36-9+deb12u15 | DLA-4975-1 |
| Ubuntu 26.04 LTS | 2.43-2ubuntu2.8 | USN-9730-1 |
| Ubuntu 24.04 LTS | 2.39-0ubuntu8.13 | USN-9730-1 |
| Ubuntu 22.04 LTS | 2.35-0ubuntu3.19 | USN-9730-1 |

Si tu versión es igual o posterior, ya estás protegido contra esta falla. Si usas Ubuntu 20.04, la página de Ubuntu para esta CVE la marca como vulnerable en su tabla pública. El rastreador de Debian tampoco lista Debian 11 entre las versiones con paquete corregido. Si tienes servidores con alguna de esas dos versiones, es momento de planear la migración.

### 2. Actualiza

En Debian y Ubuntu:

```bash
sudo apt update
sudo apt upgrade
```

Vuelve a correr el comando del paso 1 para confirmar la nueva versión. En RHEL, Fedora o Amazon Linux, la indicación de Wakefield es la misma: actualizar glibc con el gestor de paquetes de la distribución, que en esos sistemas es `dnf` (`sudo dnf upgrade glibc`). Cuando puedas, reinicia el servidor para que ningún proceso siga usando la librería anterior.

### 3. Revisa tus contenedores

Si usas Docker, el paquete que cuenta es el de la imagen, no el del servidor. Reconstruye las imágenes basadas en Debian o Ubuntu con la base actualizada (`docker build --pull`). Si corres la imagen oficial de `postgres` o `postgis`, actualízala también: es la excepción que encontró Wakefield.

### 4. Si no puedes actualizar hoy

No hay un ajuste de configuración oficial que reemplace el parche. Mientras lo aplicas, reduce quién puede ejecutar comandos en el servidor: revisa qué cuentas existen (`getent passwd`), quita las que sobran y asegúrate de que las aplicaciones web corren con un usuario sin shell de inicio de sesión.

## En resumen

1. glib\*hit (CVE-2026-136270) permite a cualquier usuario local volverse root a través de programas como `su`, `sudo` o `passwd`, en glibc 2.2 a 2.44.
2. Wakefield lo logró en Debian 11 a 13, Ubuntu de escritorio, RHEL 8 y 9, Fedora, Amazon Linux 2023, openSUSE y Arch. Alpine, las imágenes de nube de Ubuntu sin idiomas y la mayoría de contenedores no están afectados.
3. El parche salió el 8 de diciembre y los detalles técnicos el 29. No hay reportes de explotación ni exploit publicado.
4. Revisa la versión de `libc6` con `dpkg-query` y compárala con la tabla.
5. Si está atrasada, actualiza con `apt` o `dnf`, reconstruye tus imágenes de Docker y reinicia cuando puedas.
