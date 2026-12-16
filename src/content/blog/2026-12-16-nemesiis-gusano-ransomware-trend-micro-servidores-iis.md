---
titulo: 'NemesIIS, una semana después: gusano, ransomware y 3.700 servidores IIS atacados. Por qué parchear no basta'
descripcion: 'La falla de IIS y ASP.NET ya tiene un gusano, casos de ransomware y víctimas como Trend Micro y decenas de entidades de EE. UU. Qué revisar aunque ya hayas parcheado.'
fecha: 2026-12-16
categoria: ciberataques
michi: antifaz
etiquetas: ['NemesIIS', 'CVE-2026-142748', 'IIS', 'ASP.NET', 'Windows Server', 'ARTEX', 'Trend Micro', 'Ransomware']
formato: reel
resumen:
    - 'La falla NemesIIS de [IIS](i i ese) con ASP.NET pasó de aviso a **ataque masivo**: Huntress ya cuenta más de 3.700 servidores afectados.'
    - 'Infrawatch encontró puertas traseras en 81 servidores del gobierno de Estados Unidos, plantadas en menos de 13 horas con ayuda de una herramienta de IA.'
    - 'Trend Micro confirmó que le robaron datos de su portal de socios desde un servidor IIS.'
    - 'Microsoft reporta un **gusano** que se copia solo entre servidores, y Huntress vio ransomware en servidores con Windows Server 2012 R2.'
    - 'Parchear no saca al intruso: reinicia, cambia la machineKey y busca archivos y tareas programadas que no reconozcas.'
fuentes:
    - titulo: 'Microsoft Security Blog: Critical ASP.NET and IIS vulnerabilities, exploitation, mitigation and Microsoft Defender guidance (11 de diciembre, actualizado el 15)'
      url: 'https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/'
    - titulo: 'Infrawatch: ARTEX NemesIIS Campaign Compromised 81 U.S. Government Servers (11 de diciembre)'
      url: 'https://infrawatch.com/blog/artex-us-government-servers-nemesiis'
    - titulo: 'SOCRadar: U.S. Government Hit by NemesIIS (CVE-2026-142748) Hours After PoC'
      url: 'https://socradar.io/blog/us-government-exploitation-nemesiis-cve-2026-142748/'
    - titulo: 'SOCRadar: Global NemesIIS (CVE-2026-142748) Campaign Hits 532 IIS Servers'
      url: 'https://socradar.io/blog/global-nemesiis-campaign-cve-2026-142748/'
    - titulo: 'Huntress: Exploitation of NemesIIS (CVE-2026-142748) Targets IIS Servers Running ASP.NET'
      url: 'https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet'
    - titulo: 'Trend Micro: お客さま情報の漏洩に関するお知らせ (aviso de filtración de información de clientes, 15 de diciembre)'
      url: 'https://www.trendmicro.com/ja_jp/about/announce/announces-20261215-01.html'
---

El 10 de diciembre contamos aquí qué es [NemesIIS](/blog/nemesiis-iis-aspnet-cve-2026-142748-actualiza/), la falla CVE-2026-142748 que permite ejecutar código en IIS con ASP.NET sobre .NET Framework con una sola petición y sin contraseña. Ese día ya estaba en el catálogo de fallas explotadas de CISA. Una semana después, los informes de Microsoft y de varias firmas de seguridad muestran lo que pasó con los servidores que no se actualizaron a tiempo, y también con algunos que sí se actualizaron.

El resumen corto: hubo explotación masiva en horas, puertas traseras en decenas de entidades públicas de Estados Unidos, una filtración confirmada en Trend Micro, un gusano que se propaga solo y casos de ransomware. Y casi todos los informes repiten lo mismo: instalar el parche no saca a quien ya entró.

## Qué pasó, según cada fuente

### La velocidad: miles de servidores en dos días

Huntress, que monitorea equipos de miles de empresas, publicó un conteo que fue actualizando. Su primera cifra, el 9 de diciembre a las 16:37 UTC, era de más de 532 servidores afectados. El 15 de diciembre a las 19:21 UTC iba en **3.722 servidores de unas 3.354 organizaciones**. La mayor velocidad fue la noche del 9 de diciembre (hora UTC), con unos 145 servidores nuevos comprometidos por hora. Huntress aclara que muchos casos fueron solo sondeo y que cuenta únicamente los entornos que vigila.

Para dimensionar: Infrawatch contó el 11 de diciembre unos 510.000 servidores IIS con ASP.NET clásico expuestos a internet, cerca de 110.000 de ellos en Estados Unidos.

### El gobierno de Estados Unidos

Infrawatch encontró expuesta la carpeta de trabajo de un atacante y reconstruyó lo que hizo. Según su informe del 11 de diciembre:

| Nivel | Entidades | Servidores | Control total (SYSTEM) |
| --- | --- | --- | --- |
| Agencias y tribunales federales | 10 | 11 | 7 |
| Agencias estatales | 10 | 16 | 5 |
| Ciudades, condados y pueblos | 45 | 54 | 19 |
| **Total** | **65** | **81** | **31** |

Todo ocurrió en menos de 13 horas, entre el 9 y el 10 de diciembre. El atacante también intentó entrar a por lo menos 1.386 servidores militares, sin éxito. Infrawatch estima que pasaron unas 23 horas entre la publicación del parche y el primer acceso, y considera «casi seguro» que el atacante usó ARTEX, un marco de ataque automatizado con IA, por el vocabulario de sus registros y la estructura de sus carpetas. En su actualización del 12 de diciembre, SOCRadar subió el conteo del mismo operador a 150 web shells en 92 servidores de 78 organizaciones, con acceso registrado en más de 30 estados. Las cifras salen de los registros del propio atacante: ninguna de las dos firmas confirmó cada caso por separado.

### Un segundo operador, con 532 servidores en 56 países

SOCRadar describe otro grupo, sin relación con el anterior, que el 10 de diciembre probó 25.405 servidores IIS y dejó un cargador en memoria en 532 de ellos, repartidos en 56 países (155 en Estados Unidos, 73 en Irán, 59 en China). En 23 organizaciones pasó a robar credenciales, buzones de correo o bases de datos. Este grupo usaba ARTEX con un modelo de DeepSeek para el reconocimiento, pero SOCRadar dice que las intrusiones las hizo a mano. Lo importante de este caso: el cargador corre dentro del proceso `w3wp.exe` y **no escribe nada en disco**, así que buscar archivos sospechosos no lo encuentra.

### Trend Micro

El 15 de diciembre, la empresa de seguridad japonesa publicó un aviso: la atacaron con NemesIIS y se filtró información de uno de sus servidores IIS. Los datos expuestos son del portal de socios: nombre, empresa, correo, usuario y contraseña del portal. Trend Micro dice que identificó más de 50.000 activos en su grupo que podían estar afectados, que reseteó las contraseñas comprometidas, que no ha visto accesos indebidos con esos datos y que sus productos y servicios no se vieron afectados.

### El gusano y el ransomware

Microsoft actualizó su guía el 15 de diciembre para describir un **gusano**: explota la falla, descarga un programa llamado `iis.exe`, crea tareas programadas con privilegios de SYSTEM llamadas `WinDefUpd` y `WinDefUpdBoot`, intenta añadir exclusiones al antivirus de Microsoft Defender y busca nuevos servidores vulnerables recorriendo rangos de IP por país.

Huntress, por su parte, reportó el 12 de diciembre un número limitado de casos de ransomware, todos en servidores con **Windows Server 2012 R2**. El programa detiene servicios de bases de datos (incluidos SQL Server y MySQL) y cifra los archivos con la extensión `.sorry`. Según Huntress, cerca del 8 % de los servidores afectados que vio corrían esa versión, que no tiene parche listado para esta falla.

## Por qué parchear no basta

Este es el aporte práctico de la semana, y las fuentes coinciden:

1. **Sin reinicio no hay parche.** Microsoft dice que reiniciar IIS o reciclar los grupos de aplicaciones no es suficiente: hay que reiniciar el servidor. Huntress vio servidores explotados otra vez mientras el reinicio seguía pendiente, aunque la herramienta de actualizaciones mostraba el parche como instalado.
2. **La machineKey robada sigue sirviendo.** Varios atacantes buscaron la `machineKey` de ASP.NET. SOCRadar registró su extracción en más de 30 servidores y Huntress vio un módulo en memoria dedicado a extraerla. Con esa llave se puede volver a ejecutar código después del parche. Microsoft recomienda tratarla como expuesta y reemplazarla si sospechas explotación.
3. **Lo que ya instalaron se queda.** Web shells, tareas programadas, mineros de criptomonedas y cuentas nuevas sobreviven al parche y al reinicio. Por eso SOCRadar recomienda reconstruir el servidor cuando hay una web shell confirmada, en lugar de limpiarlo a mano, y Huntress pide tratar como comprometido cualquier servidor expuesto que no estaba parcheado.

## Cómo revisar tu servidor

Los comandos son de PowerShell, como administrador. Si no sabes si tu servidor tiene ASP.NET activo, empieza por los pasos de la [entrada del 10 de diciembre](/blog/nemesiis-iis-aspnet-cve-2026-142748-actualiza/).

### 1. Confirma que el reinicio sí ocurrió

Compara la fecha del último arranque con la fecha en que instalaste la actualización:

```powershell
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending'
```

Si el segundo comando devuelve `True`, hay un reinicio pendiente y el servidor sigue expuesto.

### 2. Busca las tareas del gusano y exclusiones raras en Defender

```powershell
Get-ScheduledTask -TaskName 'WinDefUpd*' -ErrorAction SilentlyContinue
Get-MpPreference | Select-Object -ExpandProperty ExclusionPath
```

Cualquier tarea con esos nombres o una exclusión que nadie de tu equipo agregó es señal de compromiso.

### 3. Busca archivos ocultos en las carpetas web

Los atacantes dejaron archivos `.aspx`, `.ashx` y hasta una extensión inventada, `.q7x`, marcados como ocultos y a veces con fechas alteradas para parecer viejos. Por eso conviene filtrar por atributo y no solo por fecha:

```powershell
Get-ChildItem -Path 'C:\inetpub' -Recurse -Force -Include *.aspx,*.ashx,*.q7x |
    Where-Object { $_.Attributes -match 'Hidden' -or $_.LastWriteTime -gt '2026-12-08' }
```

Ajusta la ruta si tus sitios viven en otra carpeta.

### 4. Revisa los logs de IIS

Infrawatch y SOCRadar coinciden en un agente de usuario usado por la herramienta de explotación:

```powershell
Select-String -Path 'C:\inetpub\logs\LogFiles\W3SVC*\*.log' -Pattern 'nemesiis-cve-2026-142748-poc' -SimpleMatch
```

Que no aparezca no significa que estés limpio: otros operadores usaron variantes propias.

### 5. Si algo aparece

Aísla el servidor, guarda los logs, cambia la `machineKey` (Microsoft explica cómo según si es un solo servidor o una granja) y rota las credenciales que estén en `web.config`: cadenas de conexión, claves de API y la cuenta del grupo de aplicaciones. Si hubo web shell, lo más seguro es reconstruir desde un respaldo anterior al 8 de diciembre.

## Qué deja para quien desarrolla

Esto es análisis a partir de los informes, no un dato de las fuentes.

- **El tiempo para parchear se midió en horas.** Entre el parche y el primer acceso a un servidor del gobierno pasaron unas 23 horas, según Infrawatch. Con herramientas como ARTEX, el atacante prueba miles de objetivos a la vez. Si tu proceso de actualizaciones de Windows Server espera la ventana de mantenimiento del mes, ese proceso ya no alcanza para fallas críticas expuestas a internet.
- **El caso de Trend Micro muestra que el riesgo no está solo en tu app.** El servidor afectado era un portal de socios. Muchas empresas tienen portales parecidos, montados hace años en ASP.NET clásico, que nadie considera críticos hasta que filtran datos. En Colombia, una filtración de datos personales activa además las obligaciones de la Ley 1581 de 2012 frente a la Superintendencia de Industria y Comercio.
- **Windows Server 2012 R2 es la puerta más fácil.** Fue donde Huntress vio el ransomware y no tiene parche listado para esta falla. Si todavía tienes uno publicado, sácalo de internet o ponlo detrás de una VPN mientras migras.
- **Una contraseña reutilizada amplía el daño.** Trend Micro pidió a sus socios cambiarla en otros servicios donde usaran la misma. Si tu portal tiene usuarios externos, guarda las contraseñas con un hash fuerte.

Si ya actualizaste el 9 o 10 de diciembre, reiniciaste y nada de lo anterior aparece, lo más probable es que estés bien. Revisa también la [actualización fuera de ciclo para CVE-2026-105519](/blog/iis-cve-2026-105519-parche-fuera-de-ciclo/), otra falla de IIS que Microsoft corrigió el 10 de diciembre y que necesita su propio parche y su propio reinicio.

## Resumen

1. NemesIIS (CVE-2026-142748) pasó a explotación masiva: Huntress cuenta 3.722 servidores afectados al 15 de diciembre.
2. Infrawatch documentó puertas traseras en 81 servidores de 65 entidades públicas de Estados Unidos, y Trend Micro confirmó una filtración de su portal de socios.
3. Microsoft describe un gusano que se propaga solo, y Huntress vio ransomware en Windows Server 2012 R2.
4. Instala la actualización de .NET Framework del 8 de diciembre y **reinicia el servidor**: reciclar IIS no basta.
5. Busca las tareas `WinDefUpd`, exclusiones en Defender y archivos `.aspx`, `.ashx` o `.q7x` ocultos.
6. Si el servidor estuvo expuesto antes del parche, cambia la `machineKey` y las credenciales de `web.config`, y reconstruye si encuentras una web shell.
