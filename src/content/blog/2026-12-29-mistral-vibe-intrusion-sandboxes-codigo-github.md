---
titulo: 'Mistral confirma que un intruso entró a sandboxes de Vibe con código de GitHub: qué revisar si lo usas'
descripcion: 'Un tercero accedió a sandboxes de Mistral Vibe creados el 3 y 4 de noviembre. Pudo haber código, archivos y claves. Qué hacer si usaste Vibe esos días.'
fecha: 2026-12-29
categoria: ciberataques
michi: antifaz
etiquetas: ['Mistral', 'Mistral Vibe', 'Agentes de IA', 'GitHub', 'Filtración', 'Secretos']
formato: carrusel
resumen:
    - 'Mistral confirmó que un tercero entró a un **número limitado** de sandboxes de Vibe, los espacios donde su agente trabaja con tu código.'
    - 'Solo se afectaron sandboxes creados el 3 y 4 de noviembre que estaban activos durante el ataque. Mistral avisó a los clientes el 24 de diciembre.'
    - 'Pudo haber código traído de GitHub, archivos subidos, historial de sesiones y claves. Mistral admite que **no sabe** qué había en cada uno.'
    - 'Si usaste Vibe esos días: cambia toda clave que hayas puesto en el sandbox, revisa la autorización de la app de Mistral en GitHub y lo que se subió desde el 3 de noviembre.'
    - 'La lección: un agente de IA en la nube es un lugar más donde viven tu código y tus secretos. Dale solo credenciales de prueba y con permisos mínimos.'
fuentes:
    - titulo: 'Le Figaro (AFP): «Incident de sécurité» en novembre chez Mistral, qui a depuis renforcé sa plateforme (27 de diciembre de 2026)'
      url: 'https://www.lefigaro.fr/secteur/high-tech/ia-incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-20261227'
    - titulo: 'ActuIA: Mistral AI prévient des utilisateurs de Vibe d''une intrusion survenue début novembre (27 de diciembre de 2026)'
      url: 'https://www.actuia.com/actualite/mistral-ai-previent-des-utilisateurs-de-vibe-dune-intrusion-survenue-debut-novembre/'
    - titulo: 'The Hacker News: Intruder Breached Mistral AI''s Vibe Sandboxes (28 de diciembre de 2026)'
      url: 'https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html'
    - titulo: 'Mistral Docs: Vibe Code Web, sandbox environment'
      url: 'https://docs.mistral.ai/vibe/code/web/sandbox-environment'
    - titulo: 'Mistral Docs: Vibe Code Web, GitHub repositories and permissions'
      url: 'https://docs.mistral.ai/vibe/code/web/github-repositories-permissions'
    - titulo: 'Mistral Docs: Security advisories'
      url: 'https://docs.mistral.ai/resources/security-advisories'
    - titulo: 'GitHub Docs: Reviewing and revoking authorization of GitHub Apps'
      url: 'https://docs.github.com/en/apps/using-github-apps/reviewing-and-revoking-authorization-of-github-apps'
    - titulo: 'GitHub Docs: Reviewing the audit log for your organization (Enterprise Cloud)'
      url: 'https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization'
    - titulo: 'GitHub Docs: Reviewing your security log'
      url: 'https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-security-log'
---

Mistral, la empresa francesa de IA, confirmó el domingo 27 de diciembre que en noviembre sufrió un incidente de seguridad: un tercero no identificado entró a algunos de los sandboxes de Vibe, los espacios de trabajo temporales en la nube donde su agente ejecuta tareas, incluidas las de programación sobre repositorios de GitHub. La empresa dice que contuvo el acceso en pocas horas. El problema es lo que no sabe: qué datos había en cada sandbox.

Para quien programa con agentes en la nube, la noticia importa por algo más que Mistral. Lo comprometido no fue una clave de API ni un panel de administración, sino el entorno donde el agente tenía clonado el código de sus usuarios y, posiblemente, sus secretos.

## Qué pasó

Los hechos confirmados vienen de dos lugares: la declaración de Mistral a la agencia AFP y el correo que la empresa envió el 24 de diciembre a usuarios afectados, que difundió el observatorio francés cyberattaque.org y que citan AFP y ActuIA.

- Un tercero no identificado accedió a un **número limitado** de sandboxes de Vibe.
- Solo se afectaron sandboxes **creados el 3 y el 4 de noviembre** y que estaban activos mientras duró el ataque.
- Según Mistral, el acceso no autorizado se contuvo en pocas horas, las credenciales de sistema robadas se revocaron y todos los sandboxes afectados se dieron de baja.
- La empresa dice que nada de lo que se compartió con Vibe después del 4 de noviembre está afectado.
- Los clientes afectados recibieron aviso directo por correo el 24 de diciembre, unas siete semanas después de la intrusión.

### Qué pudo quedar expuesto

Según el correo, citado por ActuIA, un sandbox afectado pudo contener código fuente traído de GitHub, archivos subidos por el usuario, el contenido y el historial de la sesión, y las claves o secretos que hubiera dentro. Mistral reconoce que no puede confirmar con precisión qué datos estaban en cada sandbox. Tampoco está establecido que el intruso se haya llevado algo.

### Lo que todavía no se sabe

| Pregunta | Estado al 28 de diciembre |
| --- | --- |
| Cómo entró el intruso | Mistral no lo ha dicho |
| Cuándo detectó la intrusión | No aparece en el correo ni en la declaración |
| Cuántos clientes se afectaron | No lo ha dicho |
| Si el intruso alcanzó los tokens de GitHub de los sandboxes | No lo ha dicho |
| Aviso público de seguridad | No hay: la página de avisos de Mistral no menciona el incidente |

Mistral tiene una página de avisos de seguridad con tres entradas este año, la más reciente de septiembre, y este incidente no figura ahí. Todo lo que se sabe llegó por un correo privado y por la prensa.

## Por qué un sandbox comprometido es delicado

La documentación de Mistral explica qué hay dentro de un sandbox de Vibe Code Web, y eso ayuda a dimensionar el riesgo:

- Cada sesión tiene su propio sandbox aislado, que se borra al terminar la sesión y no puede llegar a tu computador.
- Dentro hay una imagen de Linux con herramientas de desarrollo, una **copia clonada del repositorio** que elegiste y un **token de acceso de usuario** de la GitHub App de Mistral, que sirve para clonar, crear ramas, hacer commits, push y abrir pull requests.
- Ese token tiene los permisos más estrechos entre los tuyos en el repositorio y los que le diste a la app. Los commits quedan a tu nombre.
- El agente no puede saltarse protecciones de rama, revisiones obligatorias, CODEOWNERS ni checks requeridos.
- La propia documentación pide no exponer secretos de producción en el sandbox y usar credenciales de prueba con permisos mínimos.

Dicho de otra forma: si el intruso llegó a un sandbox activo, tenía enfrente tu código y una credencial que podía escribir en tu repositorio con tu nombre, salvo donde tus reglas de rama lo impidieran. Mistral no ha confirmado que eso haya pasado. Pero es el escenario que hay que descartar.

## Cómo comprobar si te afecta

Esta sección es aporte propio a partir de la documentación de Mistral y de GitHub.

### 1. Mira si usaste Vibe el 3 o el 4 de noviembre

Si recibiste el correo del 24 de diciembre, estás en el grupo afectado. Si no lo recibiste pero usaste Vibe esos dos días, revisa la bandeja de spam y el historial de sesiones de tu cuenta antes de descartarlo.

### 2. Cambia lo que hayas puesto dentro del sandbox

Es lo que pide Mistral: revocar y reemplazar cualquier credencial que haya estado en un sandbox afectado. Piensa en archivos `.env` que hayas subido o que estuvieran en el repositorio, claves de API pegadas en el chat, tokens de bases de datos de prueba y llaves de servicios externos. Si el repositorio tiene secretos versionados, también cuentan, porque el sandbox lo clonó entero.

### 3. Revisa la autorización de la app de Mistral en GitHub

En GitHub, ve a tu foto de perfil, **Settings**, sección **Integrations**, **Applications**, pestaña **Authorized GitHub Apps**. Si no vas a seguir usando Vibe, revoca la autorización. Ojo: según Mistral, revocarla impide sesiones nuevas, pero las ramas, commits y pull requests que ya se subieron se quedan en GitHub. Hay que revisarlos aparte.

### 4. Revisa lo que llegó a tus repositorios desde el 3 de noviembre

Desde la carpeta del proyecto, trae todas las ramas y lista los commits recientes con su autor y fecha:

```bash
git fetch --all --prune
git log --all --since="2026-11-03" --format="%h %ad %an %s" --date=iso
```

Busca commits que no reconozcas, sobre todo en archivos sensibles: flujos de GitHub Actions (`.github/workflows/`), `package.json`, `composer.json` y scripts de despliegue. Ten presente que la fecha de un commit la pone quien lo crea, así que este listado orienta pero no prueba nada. Revisa también las ramas y pull requests abiertos que no recuerdes haber creado.

### 5. No cuentes con los registros de GitHub para esas fechas

GitHub guarda los eventos de Git del registro de auditoría (clones, push) solo **siete días**, según su documentación para Enterprise Cloud; el resto de eventos dura hasta siete meses. El registro de seguridad de una cuenta personal cubre los últimos 90 días. Como el aviso llegó siete semanas después, los eventos de Git del 3 y 4 de noviembre ya no existen. La revisión del paso 4 es lo que te queda.

## La lección para quien desarrolla

Esto es análisis a partir de los hechos anteriores.

En noviembre y diciembre el blog ha contado varios incidentes en los que lo robado fueron secretos guardados en servicios de terceros: las [variables de entorno en Railway](/blog/railway-hackeo-claves-ia-variables-entorno/) y las [claves de IA en las trazas de PostHog](/blog/posthog-hackeo-claves-ia-trazas-llm/). El caso de Mistral añade un lugar nuevo a la lista: el entorno de trabajo del agente. Cada vez que le das a un agente en la nube tu repositorio y un `.env` para que corra las pruebas, ese sandbox pasa a ser parte de tu superficie de ataque, aunque dure una hora.

Algunas reglas que salen de aquí:

- **Secretos de prueba, nunca de producción.** Lo dice la documentación de Mistral y aplica a cualquier agente en la nube. Si el agente necesita una base de datos, que sea una de prueba con datos falsos.
- **Permisos mínimos para la app.** Instala la GitHub App solo en los repositorios que de verdad vas a usar con el agente, no en toda la cuenta u organización.
- **Protege las ramas importantes.** Las protecciones de rama y las revisiones obligatorias son justo lo que el token del agente no puede saltarse. Si `main` exige pull request revisado, un token robado no puede meter código directo a producción.
- **No guardes secretos en el repositorio.** Un sandbox clona todo. Lo que está versionado viaja con él.
- **Pídele a tu proveedor cómo avisa.** Siete semanas entre la intrusión y el correo, sin aviso público, es mucho tiempo para claves que siguen activas. Antes de conectar un agente a repositorios de clientes, vale la pena saber cómo te enterarías de un incidente.


## En resumen

1. Mistral confirmó que un tercero entró a un número limitado de sandboxes de Vibe creados el 3 y 4 de noviembre, y avisó a los afectados el 24 de diciembre.
2. Pudo haber código de GitHub, archivos, historial de sesiones y secretos. Mistral no sabe con precisión qué había en cada sandbox ni ha dicho cómo entró el intruso.
3. Si usaste Vibe esos días, cambia toda credencial que haya estado en el sandbox, incluidos los secretos versionados del repositorio.
4. Revisa la autorización de la app de Mistral en GitHub y los commits, ramas y pull requests desde el 3 de noviembre: revocar no borra lo que ya se subió.
5. Trata a cualquier agente de IA en la nube como un servidor más: secretos de prueba, permisos mínimos y ramas protegidas.
