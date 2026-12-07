# SKILL-LOG — Skills de 4Geeks

## Contexto previo: información usada para las cuatro skills

Para construir las cuatro skills de 4Geeks (`authenticate-4geeks`, `list-4geeks-projects`, `4geeks-pending-work` y `4geeks-course-progress`), Nico proporcionó o confirmó durante la conversación:

- La URL base de BreatheCode: `https://breathecode.herokuapp.com`.
- Que la autenticación debía usar `TOKEN_4GEEKS` desde el entorno, sin leer archivos de configuración ni exponer el valor.
- El documento `STUDENT_API_CALLS_REFERENCE.es.md` como referencia de endpoints y parámetros.
- Para listar proyectos: consultar las tareas asignadas con tipo `PROJECT` y mostrar el estado actual.
- Para trabajos pendientes: listar los proyectos `PENDING` y explicar brevemente qué falta, sin inventar instrucciones cuando la respuesta no las trae.
- Para progreso del curso: inicialmente indicó el slug `spain-aie-alumni-fs`; luego precisó que el cohorte de IA que debía consultarse era ID `1688`, con slug de curso `full-stack-with-ai`. Acordamos medir progreso de tareas por entrega y revisión, no afirmar que eso equivale a completar todo el temario.

El documento `STUDENT_API_CALLS_REFERENCE.es.md` se usó como referencia para autenticación, assignments, cohortes y activity. En particular documenta `GET /v1/assignment/user/me/task` con filtros `cohort`, `task_status`, `task_type`, `limit` y `offset`; describe los estados `PENDING`, `DONE`, `APPROVED` y `REJECTED`; y menciona `GET /v1/activity/cohort/{cohort_id}`. La guía no basta por sí sola para confirmar el esquema completo de cada respuesta, por lo que los resultados se verificaron con consultas de solo lectura.

Nico corroboró en paralelo con Postman las cuatro skills y sus resultados. Esta nota registra esa confirmación reportada por Nico; no implica que el agente haya inspeccionado las ejecuciones de Postman.

## Registro de las cuatro skills

Cada entrada incluye el prompt natural que inició la skill, su función, los endpoints relevantes documentados/usados y una evidencia de prueba disponible. Los ejemplos son resultados del agente; la corroboración paralela de Nico con Postman se registra arriba.

### 1. `authenticate-4geeks`

**Prompt(s) de Nico:** En el historial recuperable no encontré el prompt exacto que inició la creación de esta skill. La petición de ejecución sí consta como «Ejecuta la skill authenticate-4geeks». No presento la frase de ejecución como si fuera el prompt de construcción.

**Qué hace:** comprueba la autenticación configurada mediante una petición de lectura. Usa `TOKEN_4GEEKS` solo desde el entorno y no revela el token.

**Endpoint:** `GET /v1/admissions/user/me`.

**Resultado enviado en el chat:** «La autenticación funciona: el endpoint `/v1/admissions/user/me` respondió HTTP 200 y devolvió el perfil del estudiante. La skill no muestra ni registra el token».

Nico indicó que corroboró también la skill y su resultado con Postman.

### 2. `list-4geeks-projects`

**Prompt de Nico, literal:** Quiero darte la habilidad de conectarte a mi cuenta de 4Geeks usando mi token de estudiante, sin que tenga que desarrollar código de mi parte. ¿Qué debemos hacer? Desarrollemos la primera skill que es de autentificación, que inputs necesitas? como resultado deberíamos poder verificar que el token es valido y la sesión está activa.

**Qué hace:** lista los proyectos asignados al estudiante y resume su estado, distinguiendo pendientes, entregados y calificados según los campos devueltos.

**Endpoint:** `GET /v1/assignment/user/me/task` con filtro de tipo de tarea `PROJECT` y parámetros de paginación (`limit`/`offset`).

**Resultado enviado en el chat:**

> El endpoint devolvió 44 proyectos asignados. Estado consultado ahora; «entregado» no implica que ya esté calificado.
>
> *Pendientes*
> - Build Your IT Resume — Building Your Tech Profile Spain
> - Domain Name Generator — Start Coding using Javascript 1
> - Choosing Your Vibe Coding Tools Wisely — Full Stack with AI
> - Building Project Requirements With AI — Full Stack with AI
> - My 4Geeks Assistant — Teaching OpenClaw to Track Your Progress — Advanced personal assistants with Openclaw
> - Company Monorepo Containerization — Container applications with Docker
>
> *Entregados, pendientes de calificación*
> - Setting Up Your Personal AI Agent with OpenClaw
> - Connect Your Agent: Telegram, Google Drive & Calendar
> - My Agent, My Way: Teaching Your Personal Assistant New Skills
> - Enhacing development with agent skills - Financial dashboard
> - Milestone — AI-driven Engineering
> - Milestone 0 — Choose Your Company
> - Building context from an existing project - Financial dashboard
> - Applying Spec Driven Development - Financial dashboard
>
> *Calificados: aprobados*
> Los otros 30 proyectos figuran aprobados.

Nico indicó que corroboró también el resultado con Postman.

### 3. `4geeks-pending-work`

**Prompt de Nico, literal:** «Crea una nueva skill - El objetivo es obtener los trabajos pendientes, y especificar que me falta hacer en cada uno de ellos de forma breve».

La ejecución solicitada después fue: «ejecuta 4geeks pending work».

**Qué hace:** obtiene proyectos con estado `PENDING` y añade un próximo paso breve solo si los datos disponibles lo respaldan; si no, indica revisar las instrucciones del proyecto en 4Geeks.

**Endpoint:** `GET /v1/assignment/user/me/task?limit=100&offset=0`, con paginación cuando la respuesta la indica; filtrado local por proyecto y `PENDING`.

**Resultado enviado en el chat:**

> Encontré 6 proyectos pendientes. La respuesta de la API no trae descripciones ni instrucciones para estos, así que no puedo precisar tareas faltantes sin inventar; te indico revisar las instrucciones de cada proyecto en 4Geeks:
>
> - **Build Your IT Resume** — revisar instrucciones del proyecto.
> - **Domain Name Generator** — revisar instrucciones del proyecto.
> - **Choosing Your Vibe Coding Tools Wisely** — revisar instrucciones del proyecto.
> - **Building Project Requirements With AI** — revisar instrucciones del proyecto.
> - **My 4Geeks Assistant — Teaching OpenClaw to Track Your Progress** — revisar instrucciones del proyecto.
> - **Company Monorepo Containerization** — revisar instrucciones del proyecto.

Nico indicó que corroboró también la skill y su resultado con Postman.

### 4. `4geeks-course-progress`

**Prompt de Nico, literal:** «Creemos una nueva skill en la cual me da el resumen del progreso del curso **spain-aie-alumni-fs**».

Las precisiones posteriores también formaron parte del diseño: «Modifiquemos la skill para que use el iD del cohort : "id": 1688 ```markdown - **GET** `/v1/activity/cohort/{cohort_id}` - **Parámetro de ruta:** **cohort_id** puede ser id numérico o slug del cohorte. - **Respuesta:** actividad agregada o por miembros del cohorte (comparación de progreso). más simple que hacer un fetch a todas las cohorts ```»; luego indicó el slug `full-stack-with-ai`, cómo obtener `academy_id`, probó el endpoint de actividad y pidió basar el progreso en tareas entregadas/aprobadas mediante `task_status`, filtrando el cohorte AI. Finalmente se acordó separar entrega de aprobación y no llamar a eso finalización completa del curso.

**Qué hace:** mide el progreso de tareas del cohorte AI `full-stack-with-ai` (ID `1688`): no entregadas, entregadas pendientes de revisión, aprobadas y rechazadas. Informa por separado avance de entrega y aprobación. No lo presenta como porcentaje de finalización del temario.

**Endpoint:** `GET /v1/assignment/user/me/task?cohort=1688&limit=100&offset=0`, siguiendo paginación si corresponde.

**Resultado enviado en el chat:**

> En el cohorte `full-stack-with-ai` (ID `1688`) hay **8 tareas**:
>
> - **Entregadas:** 8/8 (100%); ninguna está pendiente de entrega.
> - **Aprobadas:** 6/8 (75%).
> - **Esperando revisión:** 2 — *Setting Up Your Personal AI Agent with OpenClaw* y *Connect Your Agent: Telegram, Google Drive & Calendar*.
> - **Rechazadas:** 0.
>
> Esto refleja el progreso de las tareas asignadas, no la finalización de todo el curso.

La consulta de actividad `GET /v1/activity/cohort/{cohort_id}` se probó durante el desarrollo, pero BreatheCode denegó `read_activity` para la academia 6; no forma parte de la consulta de progreso final.


---

## Registro adicional: `4geeks-ai-tech-stack`

### Prompt de Nico, literal

«Creemos una nueva skill que apunte a este endpoint: /v1/registry/technology Utilizando mi token de 4 geeks en el header. El objetivo es revisar el stack tech que devuelve en el JSON y filtrarlos en relación a los que se corresponden con mi formación actual de AI ENGINEERING».

### Qué hace

Consulta el catálogo de tecnologías de 4Geeks, recorre la paginación hasta cubrir los registros informados por la API, deduplica por slug para el análisis y clasifica las tecnologías relacionadas temática o indirectamente con AI Engineering. La relación se infiere de los nombres y descripciones; el catálogo no demuestra qué cursó Nico ni su nivel de dominio.

### Endpoints utilizados

- `GET https://breathecode.herokuapp.com/v1/registry/technology?limit=100&offset=<n>`
- Se utiliza `TOKEN_4GEEKS` en el header `Authorization: Token …`; el valor nunca se documenta.
- Paginación observada: offsets 0, 100, 200, …, 1.100. Doce páginas en total; la última devolvió 62 registros.

### Resultado de prueba enviado en el chat

> La ejecución consultó las 12 páginas: **1.162 registros brutos y 934 tecnologías únicas** tras deduplicar por slug.
>
> - **Directamente relevantes:** Python, Machine Learning, Data Science, IA generativa, LLMs, ingeniería de prompts, MCP, feature engineering y regresiones.
> - **Agentes y aplicaciones de IA:** automatización con IA, coding agents, workflows, personalización y memoria de agentes; también LLM Security y FastMCP.
> - **Apoyo de datos e infraestructura:** Pandas, procesamiento y análisis de datos, bases de datos, SQL, SQLAlchemy y AWS.
>
> La clasificación es una inferencia basada en los nombres y descripciones del catálogo. No demuestra qué cursaste ni tu nivel de dominio.

Nico indicó que corroboró también la skill y su resultado con Postman.

### Nota sobre la paginación

En una ejecución previa el offset avanzó usando el número de slugs únicos, causando solapamientos y dejando posiciones sin recorrer. Se corrigió para avanzar según la cantidad bruta recibida en cada página y deduplicar solo después. En la prueba completa se recibieron 1.162 registros en páginas de 100 (11 páginas) y 62 (página final), con 934 slugs únicos.

---

## Registro adicional: `4geeks-ai-task-feedback` (reorientada como tareas no aprobadas)

### Prompt de Nico

**Idea inicial:** crear una skill que revise el feedback de las tareas desaprobadas o pendientes y lo convierta en una todo list de fixes; es decir, entender qué correcciones hacen falta y qué conviene abordar primero,el orden de visualización primero desaprobadas luego pendientes.

### Qué hace

Lista únicamente las tareas no aprobadas del cohorte indicado por `COHORT_4GEEKS`: primero las rechazadas que requieren corrección y luego las pendientes de revisión. No repite las aprobadas ni inventa arreglos. Incluye la `description` que devuelve la API, incluso cuando está vacía, y ordena dentro de cada grupo por fecha límite si existe; si no, conserva el orden de la API. Usa los valores `TOKEN_4GEEKS` y `COHORT_4GEEKS` desde sus asignaciones exactas en el `.env` autorizado, sin mostrarlos ni registrarlos. Las instrucciones internas de la skill están en inglés y la salida al usuario en español.

### Endpoints utilizados

- `GET /v1/assignment/user/me/task?cohort=<COHORT_4GEEKS>&limit=100&offset=0`, con paginación validada.
- `GET /v1/assignment/task/{task_id}` para consultar el detalle y la descripción de las tareas seleccionadas.
- Solo lecturas autenticadas; no se entregan ni modifican tareas.

### Resultado de prueba enviado en el chat

> La skill encontró **2 tareas no aprobadas** entre 8 del cohorte. Ambas figuran como `task_status=DONE` y `revision_status=PENDING`; las dos tienen `description` vacía y no hay tareas rechazadas. No había fechas límite, por lo que se mantuvo el orden del listado de la API. La respuesta confirmó el filtro de cohorte y la paginación completa.
>
> - **Setting Up Your Personal AI Agent with OpenClaw** — PROJECT; pendiente de revisión; descripción vacía; entregada el 5 de diciembre de 2026.
> - **Connect Your Agent: Telegram, Google Drive & Calendar** — PROJECT; pendiente de revisión; descripción vacía; entregada el 3 de diciembre de 2026.
