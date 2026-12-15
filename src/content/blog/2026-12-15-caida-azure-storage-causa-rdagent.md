---
titulo: 'Caída de Azure Storage: qué falló, cuánto duró y cómo preparar tu proyecto para la próxima'
descripcion: 'Una falla en el agente que gestiona los servidores de Azure Storage tumbó máquinas virtuales y bases de datos por 11 horas. Qué dijo Microsoft y qué revisar.'
fecha: 2026-12-15
categoria: tecnologia
michi: nube
etiquetas: ['Azure', 'Microsoft', 'Azure Storage', 'Caídas', 'Nube', 'Resiliencia']
formato: carrusel
resumen:
    - 'Azure Storage falló en varias regiones el 13 de diciembre y arrastró máquinas virtuales y bases de datos que dependen de él.'
    - 'El incidente duró unas **11 horas**: de las 17:20 UTC del 13 a las 04:30 UTC del 14 de diciembre, según Microsoft.'
    - 'La causa: el agente que gestiona los servidores de almacenamiento se caía o no arrancaba. Microsoft no ve indicios de un ciberataque.'
    - 'Lo que frenó el daño fue **pausar los despliegues**. El informe preliminar llegará en 72 horas.'
    - 'Si usas Azure, activa alertas de Service Health y ten un respaldo fuera del mismo proveedor.'
fuentes:
    - titulo: 'Azure status history: Azure Storage experiencing issues across multiple regions (Tracking ID YG6T-SK8)'
      url: 'https://azure.status.microsoft/en-us/status/history/'
    - titulo: 'The Register: Microsoft has broken its own cloud again, this time Azure Storage and a dozen downstream services'
      url: 'https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267'
    - titulo: 'Microsoft Learn: Create Service Health alerts for Azure service notifications'
      url: 'https://learn.microsoft.com/en-us/azure/service-health/alerts-activity-log-service-notifications-portal'
    - titulo: 'Microsoft Learn: az monitor activity-log'
      url: 'https://learn.microsoft.com/en-us/cli/azure/monitor/activity-log?view=azure-cli-latest'
---

El domingo 13 de diciembre, a las 17:20 UTC (12:20 de la tarde en Colombia), parte de la infraestructura de almacenamiento de Azure empezó a fallar en varias regiones. Como casi todo en la nube termina guardando datos en algún disco, la falla no se quedó en Azure Storage: según Microsoft, también afectó máquinas virtuales y servicios de bases de datos que dependen de ese almacenamiento. El servicio se dio por recuperado a las 04:30 UTC del lunes 14, unas 11 horas después.

Microsoft publicó un primer informe en su historial de estado con el identificador YG6T-SK8. Esto es lo que dice y qué revisar si tu proyecto vive en Azure.

## Qué pasó, según Microsoft

El informe describe la falla así: un subconjunto de la infraestructura de Azure Storage en varias regiones dejó de responder. Los clientes afectados vieron operaciones de almacenamiento fallidas, más latencia y disponibilidad intermitente. Microsoft aclara que no cayeron todos los recursos de cada región, sino algunos clústeres de almacenamiento dentro de ellas.

El origen está en el **Host Agent (RDAgent)**, el componente de software que gestiona los servidores sobre los que corre Azure Storage. El agente se cerraba de forma inesperada o no lograba arrancar, y los servidores quedaban en estado no saludable, sin poder atender peticiones. Más adelante, la investigación encontró indicios de corrupción de memoria dentro del agente.

Dos puntos importantes del informe:

- **No fue un ciberataque**, al menos según la investigación inicial: Microsoft dice que no encontró evidencia de un evento de seguridad.
- **La causa exacta sigue abierta.** Microsoft detuvo la actividad que disparaba las fallas, pero todavía investiga qué cambio concreto provocó la corrupción de memoria.

The Register añade dos datos que el informe oficial no trae: que a las 22:00 UTC la página de estado listaba al menos una docena de servicios con problemas (entre ellos Azure SQL Database, Cosmos DB, Key Vault, Service Bus, Azure Backup, Virtual Machines y Web Apps) y que un vocero de Microsoft dijo que los datos de los clientes no estuvieron en riesgo. También informa que la falla tocó todas las ubicaciones de Azure salvo China. Microsoft, en su informe, solo habla de «varias regiones» y no publica la lista.

## La cronología

Todas las horas son UTC y salen del informe de Microsoft. Para la hora de Colombia, resta cinco.

| Hora (UTC) | Qué pasó |
| --- | --- |
| 13 dic, 17:20 | Empieza el impacto: nodos de almacenamiento caídos y datos no disponibles en varias regiones. |
| 13 dic, 19:15 | Microsoft identifica un posible mecanismo de falla en el Host Agent. |
| 13 dic, 19:20 | Pausa la actividad de despliegue en sus sistemas estándar. Desde ahí, el ritmo de servidores nuevos que fallaban se estabiliza. |
| 13 dic, 20:11 | Valida un procedimiento de recuperación: limpiar el estado interno del agente, reiniciarlo y restablecer la salud del servidor sin reiniciarlo por completo. Problemas con herramientas y permisos frenan la automatización; a mano recuperan el 7 % de las unidades afectadas. |
| 13 dic, 23:46 | Logra aplicar el procedimiento en paralelo en los clústeres afectados. Vuelven las máquinas virtuales y las bases de datos. |
| 14 dic, 00:28 | Cerca del 97,8 % de los nodos afectados ya está recuperado. |
| 14 dic, 04:30 | El procedimiento llega al resto de la infraestructura. El servicio se da por recuperado. |

Microsoft promete un informe preliminar (PIR) dentro de las 72 horas siguientes a la mitigación total y un informe final con las medidas preventivas. Lo que diga ese documento puede cambiar la explicación de la causa.

## Lo que el informe deja ver

Esta sección es análisis a partir del informe oficial.

**El problema estuvo en el despliegue, no en el hardware.** La medida que estabilizó la situación fue frenar los despliegues, y Microsoft dice que la causa probable es un cambio cuya identidad todavía busca. Es un patrón que se repite: el 30 de septiembre, según otro informe del mismo historial de Azure (PIR 7Q30-010), una actualización que se reanudó en muchas regiones a la vez saturó el plano de control de las puertas de enlace de red y provocó fallas intermitentes en la administración de servicios como Application Gateway, Azure Firewall y VPN Gateway durante casi seis horas. Y en noviembre, la [caída de Microsoft 365](/blog/caida-microsoft-365-outlook-teams-causa/) tuvo a Outlook fuera de servicio más de un día.

**Tres horas para pasar del 7 % al resto.** El procedimiento de recuperación funcionaba desde las 20:11, pero la recuperación masiva llegó a las 23:46. Microsoft lo atribuye a dificultades con las herramientas de recuperación y con permisos. La lección sirve para cualquier equipo: un plan de recuperación que nunca se probó a escala falla el día que se necesita.

**«Varias regiones» a la vez.** Repartir un sistema entre regiones asume que las regiones fallan por separado. Un error en un componente común, desplegado en todas partes, rompe ese supuesto.

## Cómo revisar si te afectó

Si tienes recursos en Azure, empieza por **Service Health** en el portal: ahí aparecen los incidentes que tocaron a tu suscripción, con el mismo identificador YG6T-SK8. Microsoft aclara que los tiempos del informe son la duración total del incidente y que el impacto real varía según el cliente y el recurso.

Desde la terminal, con la CLI de Azure, puedes listar los eventos del registro de actividad de esos días y quedarte con los de salud del servicio:

```bash
az monitor activity-log list \
  --start-time 2026-12-13 \
  --offset 2d \
  --max-events 500 \
  --query "[?category.value=='ServiceHealth'].{fecha:eventTimestamp, titulo:properties.title}" \
  --output table
```

`--offset 2d` toma dos días desde la fecha de inicio y `--max-events` sube el límite de 50 que trae por defecto. Si la lista sale vacía, lo más probable es que tu suscripción no recibiera avisos de este incidente; confírmalo en el portal.

Después revisa tus propios registros entre las 17:20 UTC del 13 y las 04:30 UTC del 14: colas con trabajos fallidos, correos que no salieron, copias de seguridad que no corrieron y pagos o webhooks que quedaron a medias. The Register reporta Azure Backup entre los servicios afectados, así que vale la pena confirmar que la copia de esa noche existe.

## Qué cambia en un caso típico de aquí

También es análisis. Piensa en una pyme con una aplicación Laravel o Node en una máquina virtual de Azure y la base de datos en un servicio administrado. Ese domingo pudo quedarse sin sitio, sin base de datos y, si las copias también viven en Azure, sin forma rápida de levantar el servicio en otro lado. Tres cosas que ayudan y no cuestan mucho:

### 1. Enterarte antes que tus clientes

Crea una alerta de Service Health: en el portal, entra a **Service Health** y selecciona **Create service health alert**. Puedes elegir el tipo de evento (incidentes, mantenimientos, avisos de salud y de seguridad) y recibir el aviso por correo, SMS, notificación en la app de Azure o webhook. La documentación de Microsoft recomienda marcar todos los servicios y todas las regiones, porque solo te avisa de lo que toca las regiones donde tienes recursos. Si usas un grupo de acciones, su región debe ser «Global» para que funcione con estas alertas.

Estas alertas no cubren Resource Health, que se configura aparte, ni reemplazan un monitor externo que pruebe tu sitio desde fuera de Azure.

### 2. Una copia de respaldo en otro proveedor

Si la copia de seguridad de tu base de datos está en la misma nube que la base de datos, una caída como esta te deja sin las dos. Un `mysqldump` o `pg_dump` programado hacia un almacenamiento de otro proveedor es barato, y en un proyecto que paga servicios en dólares suele costar menos que unas horas de sitio caído.

### 3. Una página de estado fuera de tu infraestructura

Si tu página de «estamos teniendo problemas» corre en la misma máquina que se cayó, nadie la va a ver. Una página estática en otro servicio te deja avisar a tus usuarios mientras esperas.

### Criterio para decidir

- Si tu proyecto puede estar caído medio día sin perder ventas ni datos, las alertas y la copia externa bastan.
- Si no puede, la discusión es otra: réplica en otra región o en otro proveedor, con pruebas periódicas de cambio. Cuesta más, y este caso muestra que varias regiones del mismo proveedor pueden caer por la misma causa.

## Resumen en pasos

1. Entre las 17:20 UTC del 13 de diciembre y las 04:30 UTC del 14, parte de Azure Storage falló en varias regiones y arrastró máquinas virtuales y bases de datos.
2. La causa fue el Host Agent (RDAgent), que se cerraba o no arrancaba por una corrupción de memoria. Microsoft no ve un ciberataque y aún busca el cambio que lo provocó.
3. Pausar los despliegues frenó la falla. El informe preliminar llegará dentro de 72 horas y el final después.
4. Si usas Azure, revisa Service Health y tus registros de esas horas, y confirma que la copia de seguridad de esa noche existe.
5. Activa alertas de Service Health, guarda una copia fuera del mismo proveedor y ten una página de estado que no dependa de tu servidor.
