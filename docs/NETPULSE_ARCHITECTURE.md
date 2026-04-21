# NetPulse Core - Arquitectura

## Vision General

NetPulse Core esta organizado como una aplicacion Flask con servicios de dominio, modelos SQLAlchemy, API REST, panel web HTML y un scheduler simple. La base de datos principal es PostgreSQL y las migraciones se gestionan con Flask-Migrate/Alembic.

## Capas

### Web y API

- `app/api/*`: endpoints REST para salud, seguridad y monitoreo
- `app/web/routes.py`: rutas HTML del panel administrativo
- `app/templates/*`: templates Jinja para login, dashboard, actividad, logs, configuracion, resultados, incidentes, canales y reglas
- `app/templates/base.html`: layout global, header compacto, dropdowns de navegacion por grupo, variables de branding y estilos compartidos de botones/acciones
- `app/static/branding/`: ubicacion preparada para logo, favicon y fondo de login referenciados desde la configuracion visual

### Servicios de Dominio

- `AppSettingsService`
- `MonitorService`
- `MonitorCheckService`
- `CheckTypeService`
- `CheckExecutionService`
- `CheckResultService`
- `IncidentService`
- `NotificationChannelService`
- `AlertRuleService`
- `NotificationService`
- `DiscoveryService`
- `ObservabilityService`
- `AnalyticsService`
- `ActivityService`
- `AuditService`
- `authorization_service.py`
- `UserService`
- `RoleService`

### Modelos

- `security.py`: roles y usuarios
- `monitoring.py`: monitors, check_types, monitor_checks, check_results e incidents
- `alerting.py`: notification_channels y alert_rules
- `discovery.py`: discovery_jobs y discovery_results
- `settings.py`: configuracion visual activa del sistema
- `enums.py`: enums operativos

## Execution Plane

El execution plane esta activo y se apoya en `CheckExecutionService`.

Responsabilidades:

- cargar `monitor_check`
- validar que este habilitado
- resolver el tipo de check por `check_type.code`
- ejecutar HTTP/HTTPS mediante `requests.get`
- usar `check_type=http` como tipo operativo unico para targets `http://...` y `https://...`
- validar HTTP con `expected_status_code`, `allowed_status_codes`, `expected_text`, headers opcionales y timeout configurable
- ejecutar ICMP mediante `subprocess.run` y el binario `ping`
- ejecutar TCP mediante `socket.create_connection`, lectura opcional de banner y validacion simple por texto esperado
- ejecutar DNS mediante `socket.getaddrinfo`
- ejecutar TLS mediante `ssl.create_default_context`, handshake con SNI, normalizacion de hostname, validacion SAN/CN y extraccion de metadatos del certificado
- calcular `execution_status`
- calcular `operational_state`
- guardar `check_result`
- actualizar cache del `monitor_check`
- invocar `IncidentService.process_check_result`
- confirmar transaccion
- invocar notificaciones si hubo evento de incidente

Discovery tambien pertenece al execution plane, pero no al scheduler de monitoreo. `DiscoveryService` corre de forma sincrona para scopes pequenos y guarda hallazgos para revision manual.

Para evitar bloqueos largos en el worker web, discovery aplica controles conservadores:

- maximo 48 hosts por job desde el panel
- timeouts agresivos para pruebas TCP
- reverse DNS deshabilitado por defecto
- escaneo concurrente controlado en memoria
- persistencia de resultados en el hilo principal
- manejo defensivo por host para continuar si una IP falla durante la prueba de red

## Monitor Classification

`Monitor` mantiene dos clasificaciones distintas:

- `monitor_type`: clasificacion tecnica existente usada por flujos de monitoreo y discovery.
- `category`: clasificacion operativa simple para lectura humana y organizacion diaria.

Categorias controladas:

- `web`
- `api`
- `database`
- `network`
- `server`
- `printer`
- `ap`

`category` es obligatoria, se almacena como string corto en `monitors` y no crea tablas adicionales.

### Scheduler Simple

El scheduler esta implementado en `app/scheduler/runner.py`.

Componentes:

- `MonitorCheckScheduler.run_forever()`: loop principal
- `MonitorCheckScheduler.run_once()`: una pasada de ejecucion
- `_get_due_check_ids()`: seleccion de checks vencidos
- `_is_due()`: evaluacion de `last_result_at + interval_seconds`
- `_running_checks`: set local para evitar duplicados dentro del mismo proceso

Runner:

```bash
python scripts/run_scheduler.py
```

No es un worker distribuido. Si se ejecutan multiples procesos scheduler contra la misma base, no hay lock distribuido.

## Observability Plane

El observability plane esta activo mediante:

- tabla `check_results`
- cache de estado en `monitor_checks`
- tabla `incidents`
- `ObservabilityService`
- `AnalyticsService`
- vistas web de dashboard, resultados, incidentes, monitor detail y monitor_check detail
- vista web `/icmp` para diagnostico historico de monitor_checks ICMP habilitados
- vistas web de analisis operativo
- vista web `/activity` para eventos operativos resumidos
- vista web `/logs` para log tecnico reciente restringido a administradores
- endpoints API de resumen, stats y analytics
- logs de Flask y servicios
- archivo de log configurable con `LOG_FILE`

`check_results` es append-only para preservar historial de ejecuciones. `monitor_checks` mantiene campos cacheados para lectura rapida:

- `current_execution_status`
- `current_operational_state`
- `consecutive_failure_count`
- `consecutive_degraded_count`
- `last_result_at`

Metricas agregadas:

- total de monitors y monitor_checks
- checks activos
- incidentes abiertos y resueltos recientes
- distribucion actual por `operational_state`
- resumen de monitors por `category`, incluyendo conteo de monitors, checks y estados actuales
- checks con peor estado actual
- checks con mas fallas recientes
- uptime aproximado por proporcion de resultados recientes
- tendencia reciente del dashboard basada en una muestra acotada de resultados; la respuesta incluye cantidad real usada, limite interno y si el limite fue alcanzado
- vista ICMP dedicada basada en `IcmpOverviewService`, `monitor_checks`, `check_results` y `response_time_ms`
- `/icmp` muestra selector de checks ICMP y un grafico Chart.js principal del check seleccionado
- `/icmp/<id>` se conserva como compatibilidad y redirige a `/icmp?check_id=<id>`
- la serie ICMP usa `null` para cortar la linea cuando hay `down` o timeout sin latencia
- las metricas de loss 24h son aproximaciones operativas derivadas de resultados `down` en `check_results`

El uptime no es SLA exacto. Se calcula con resultados recientes para lectura operativa rapida.

La vista de dashboard no debe presentar el limite interno como si fuera siempre una cantidad alcanzada. Si hay menos resultados que el limite, la UI muestra la cantidad real disponible; si el limite se alcanza, muestra que se usaron los ultimos resultados hasta ese tope.

Analisis operativo:

- checks inestables por fallas e incidentes
- monitores con mas incidentes
- tiempo medio de recuperacion sobre incidentes resueltos
- reincidencia por multiples incidentes
- ventanas simples `24h` y `7d`

No hay motor BI, agregaciones historicas materializadas ni SLA contractual.

## Runtime Plane

El runtime operativo queda separado en dos procesos:

- aplicacion web Flask servida por Gunicorn en produccion
- scheduler simple

Scripts:

- `scripts/start_web.sh`: carga `.env` si existe y ejecuta `gunicorn run:app`
- `scripts/start_scheduler.sh`: carga `.env` si existe y ejecuta `scripts/run_scheduler.py`

Plantillas incluidas:

- `deploy/systemd/netpulse-web.service`
- `deploy/systemd/netpulse-scheduler.service`

Estas unidades son ejemplos consistentes para systemd. No se instalan automaticamente ni reemplazan la decision final de despliegue del entorno.

Validacion operativa:

- en laboratorio local WSL se instalaron units adaptadas en `/etc/systemd/system/`, sin modificar las plantillas genericas del repo
- `netpulse-web.service` quedo activo ejecutando la web con Gunicorn bajo systemd
- `netpulse-scheduler.service` quedo activo ejecutando el scheduler como proceso separado bajo systemd
- no debe mantenerse un runtime manual en paralelo con systemd; para la web esto genera conflicto por competencia de puerto/runtime
- esta validacion confirma runtime persistente de laboratorio, no un paquete instalable final ni despliegue definitivo en servidor

Variables relevantes:

- `LOG_LEVEL`
- `LOG_FILE`
- `LOG_MAX_BYTES`
- `LOG_BACKUP_COUNT`
- `LOG_RECENT_LINE_LIMIT`
- `SCHEDULER_POLL_INTERVAL_SECONDS`
- `WEB_CONCURRENCY`
- `GUNICORN_BIND`
- `GUNICORN_ACCESS_LOG`
- `GUNICORN_ERROR_LOG`

El logger agrega un `RotatingFileHandler` cuando `LOG_FILE` esta configurado. Si la ruta es relativa, se resuelve desde la raiz del proyecto. En `FLASK_ENV=production` se reduce el nivel de `werkzeug` a `WARNING` para evitar ruido propio del servidor de desarrollo; en produccion normal Gunicorn maneja el acceso/error log con sus archivos configurados.

`python run.py` se conserva para desarrollo local. No debe ser el runtime de produccion.

## Incident Plane

`IncidentService` implementa el MVP de incidentes.

Reglas:

- si un resultado queda `down` o `degraded`, solo abre incidente cuando la secuencia reciente alcanza el umbral configurado de resultados problematicos consecutivos
- si ya existe incidente abierto, actualiza ultimo resultado y estado
- si un resultado queda `up`, solo resuelve el incidente abierto cuando la secuencia reciente alcanza el umbral configurado de resultados `up` consecutivos
- al abrir emite `incident_opened`
- al resolver emite `incident_resolved`

El servicio mantiene un maximo de un incidente abierto por `monitor_check`.

Configuracion operativa actual:

- `INCIDENT_OPEN_CONSECUTIVE_FAILURES`: default `3`
- `INCIDENT_RESOLVE_CONSECUTIVE_UPS`: default `2`

Este mecanismo actua como hysteresis simple para reducir flapping y ruido de notificaciones, especialmente en checks externos.

## Alerting e Infrastructure

`NotificationService` centraliza la entrega de notificaciones. No hay colas ni reintentos persistentes: el envio ocurre de forma sincrona despues del commit del incidente.

`AlertRuleService` mantiene el modelo simple de una regla por evento. La UI de alta puede recibir una seleccion multiple de eventos y crear internamente una regla para `incident_opened`, otra para `incident_resolved`, o solo la seleccionada. La edicion continua siendo individual por regla.

Canales soportados:

- webhook
- Telegram
- email SMTP

### Webhook

Usa `requests.post` con JSON:

- `url`
- `headers`
- `timeout_seconds`

### Telegram

Usa Telegram Bot API:

- `bot_token`
- `chat_id`
- endpoint `sendMessage`
- `parse_mode=Markdown`

El token no debe imprimirse en logs. El log usa URL redactada.

### Email SMTP

Usa libreria estandar:

- `smtplib`
- `email.message.EmailMessage`

Config:

- `smtp_host`
- `smtp_port`
- `username`
- `password`
- `from_email`
- `to_emails`
- `use_tls`

El cuerpo es texto plano. No hay templates HTML.

## Security Hardening Plane

El hardening actual se concentra en secretos operativos de `notification_channels.config_json`.

Componentes:

- `authorization_service.py`: mapa simple de capacidades por rol
- `AuditService`: registro y lectura de eventos de auditoria basica
- `RoleService.ensure_base_roles`: seed idempotente de `viewer`, `operator` y `admin`
- `UserService`: alta, edicion, estado, rol y password de usuarios
- `UserService.get_user_activity_summary`: determina si un usuario puede eliminarse sin perder trazabilidad
- `RoleService`: CRUD de roles con proteccion de roles de sistema
- `redact_sensitive_config`: mascara valores sensibles al serializar configuraciones
- `merge_sensitive_config`: conserva secretos existentes cuando un formulario/API envia valores vacios o `<redacted>`
- `NotificationChannelService`: devuelve configuracion redactada para lecturas publicas y usa lectura sensible solo para formulario interno de edicion
- `NotificationService`: redacta URLs y errores antes de loguear fallas de webhook, Telegram o email
- `ActivityService`: redacta patrones sensibles al exponer lineas recientes de log en el panel

Campos tratados como sensibles:

- `bot_token`
- `password`
- `Authorization`
- `X-Api-Key`
- `X-Auth-Token`
- claves que contengan `token`, `secret` o `password`

Limitaciones:

- no hay permisos por usuario
- no hay matriz UI de permisos
- la auditoria no es exhaustiva: registra eventos relevantes seleccionados, no cada lectura ni cada cambio interno
- no hay firma criptografica ni almacenamiento inmutable de auditoria
- roles custom pueden existir, pero las capacidades efectivas actuales estan definidas para `viewer`, `operator` y `admin`
- los secretos siguen persistidos en PostgreSQL
- no hay Vault, KMS, rotacion automatica ni cifrado por campo
- los controles de acceso a base de datos, backups y panel siguen siendo responsabilidad operativa

## Activity y Logs

`ActivityService` entrega dos lecturas distintas:

- actividad operativa resumida para usuarios autenticados
- lineas recientes del log tecnico para administradores

## Layout Web y UX Operativa

El panel usa un layout global en `base.html`.

Convenciones actuales:

- branding visual leido desde base de datos mediante `AppSettingsService`
- una configuracion visual activa para todo el sistema
- `app_name`, `logo_path`, `favicon_path`, `login_background_path`, `theme_mode`, `accent_primary` y `accent_secondary` persistidos en `app_settings`
- `accent_primary` y `accent_secondary` se usan internamente como variables CSS, pero no se exponen en el formulario administrativo actual
- assets de branding referenciados por ruta estatica, normalmente `/static/branding/...`
- header compacto de una fila
- marca configurada a la izquierda, con logo opcional
- grupos de navegacion tipo dropdown en el centro
- usuario activo visible por nombre, sin email en cabecera
- accion `Salir` dentro del dropdown de usuario
- `Discovery` dentro del grupo Operacion
- `Check Types` dentro del grupo Configuracion y visible solo para admin
- tema `dark_default` con paleta oscura/ambar y modo `light_basic` funcional
- jerarquia tipografica global para titulos, textos secundarios, links, tablas, labels, `strong` y `b`
- botones de accion con sistema global reutilizable: `primary`, `secondary`, `subtle`, `ghost`, `danger` y `small`
- acciones por fila simplificadas: acciones contextuales y `Editar` quedan en listados; `Eliminar` se mueve a edicion cuando existe formulario real
- eliminacion directa se mantiene solo en vistas sin edicion real o de limpieza operativa, como discovery/results/incidentes
- contenedor principal de ancho moderadamente ampliado para aprovechar mejor pantallas grandes sin usar full-width agresivo

Los dropdowns principales se abren por hover/focus y se ocultan al salir del grupo. No se mantienen abiertos al pasar a otro grupo.

La configuracion visual se edita desde `/settings/branding`, solo admin. No hay uploads web, perfiles multiples de branding ni personalizacion avanzada por usuario.

`/activity` combina datos de `check_results`, `incidents` y `discovery_jobs`. Evita stacktraces y configuraciones sensibles.

`/logs` lee el archivo configurado por `LOG_FILE`, aplica redaccion basica y permite filtrar por texto. El acceso se restringe con un helper simple que valida `user.role.code == "admin"`.

Limitaciones:

- no hay visor tipo Kibana
- no hay bus de auditoria persistente separado
- no hay RBAC granular por modulo
- la redaccion reduce exposicion accidental, pero no reemplaza controles de acceso a archivos y host

## Access Control Plane

Roles base:

- `viewer`: observacion operativa. Puede ver dashboard, analytics, activity, incidentes, resultados y vistas de monitoreo sin acciones de mutacion.
- `operator`: operacion tecnica. Incluye capacidades de viewer, administracion de monitors y monitor_checks, ejecucion de checks y discovery. No administra el catalogo tecnico de check_types.
- `admin`: acceso completo. Incluye logs, notification channels, alert rules, usuarios, roles y configuraciones sensibles.

La politica vive en codigo mediante un mapa de capacidades por rol. No hay ACL por usuario ni matriz granular de permisos en UI.

Proteccion web:

- un `before_request` en el blueprint web valida endpoint contra capacidad requerida
- los templates usan helpers `can(...)` y `can_any(...)` para ocultar acciones no permitidas

Proteccion API:

- endpoints sensibles de `/api` requieren sesion activa y capacidad compatible
- API de usuarios y roles requiere capacidad `manage_users`
- API de check_types requiere capacidad `manage_check_types`
- endpoints de canales y reglas requieren `manage_alerting`
- endpoints de discovery requieren `manage_discovery`

## Audit Plane

La auditoria basica usa la tabla `audit_logs`.

Campos:

- `user_id`: actor, nullable para preservar eventos si el usuario se elimina o falta
- `action`: accion normalizada como `user_created` o `monitor_deleted`
- `entity_type`
- `entity_id`
- `summary`
- `metadata_json`
- `created_at`

Eventos cubiertos en esta etapa:

- usuarios: creado, actualizado, activado, desactivado, eliminado
- roles: creado, actualizado
- monitores: creado, eliminado
- discovery: job creado y result convertido
- notification channels: creado y actualizado
- alert rules: creado y actualizado

El registro de auditoria se ejecuta como best-effort en rutas web/API. Si falla, se registra error en log tecnico y no rompe una operacion principal ya confirmada.

Eliminacion controlada de usuarios:

- si el usuario no tiene actividad operativa relevante, puede eliminarse
- si tiene monitores creados/asignados, discovery jobs, canales, reglas o eventos de auditoria como actor, no puede eliminarse
- en ese caso debe desactivarse para preservar historial

## Flujo Operativo Completo

1. Se crea configuracion: `check_type`, `monitor`, `monitor_check`, `notification_channel` y `alert_rule`.
2. El scheduler detecta un `monitor_check` habilitado y vencido, o el usuario ejecuta manualmente.
3. `CheckExecutionService` ejecuta el check HTTP, ICMP, TCP, DNS o TLS.
4. Se genera un `check_result`.
5. Se evalua `execution_status` y `operational_state`.
6. Se actualiza cache del `monitor_check`.
7. `IncidentService` abre o cierra incidente.
8. Si se genero evento, se evalua `alert_rules`.
9. `NotificationService` envia a cada `notification_channel` habilitado que corresponda.
10. El usuario revisa dashboard, analytics, actividad, resultados, incidentes y logs si tiene rol admin.

## Flujo de Discovery

1. El usuario crea un `discovery_job`.
2. `DiscoveryService` expande el scope en hosts concretos.
3. Por cada host ejecuta ping y pruebas TCP conservadoras.
4. Se crea un `discovery_result` por IP.
5. Se sugieren `monitor_type` y uno o mas `check_types` candidatos.
6. El usuario revisa resultados desde UI o API.
7. El usuario abre la conversion guiada.
8. Se crea un `monitor`.
9. Si el usuario lo confirma, se crea un `monitor_check` con el `check_type` elegido explicitamente.
10. Desde ahi el activo entra al flujo normal de monitoreo.
11. El usuario puede borrar resultados o jobs de discovery sin borrar activos ya incorporados al modelo de monitoreo.

## Dependencias Externas

- PostgreSQL
- red saliente para webhook y Telegram
- servidor SMTP para email
- binario `ping` para ICMP
- resolver DNS local del servidor para checks DNS
- sockets TCP salientes para discovery de puertos comunes

## Discovery Plane

`DiscoveryService` implementa discovery asistido y conservador.

Entidades:

- `discovery_jobs`
- `discovery_results`

Capacidades:

- parsear IP unica
- parsear CIDR pequeno
- parsear rango simple como `192.168.1.10-20`
- limitar alcance a 48 hosts por job desde el panel web
- ping ICMP basico
- prueba TCP a `80`, `443`, `22`, `3389`, `445` y `161`
- reverse DNS deshabilitado por defecto para evitar bloqueos por resolucion inversa
- timeouts agresivos y concurrencia controlada para reducir riesgo de bloqueo del worker web
- sugerencia de `monitor_type`
- sugerencia de multiples `check_types` candidatos mediante `suggested_check_types`
- conversion manual a `monitor`
- creacion opcional de `monitor_check` solo cuando el operador elige un `check_type`
- ciclo de vida para borrar `discovery_results` individuales o `discovery_jobs` completos
- limpieza de discovery sin cascada hacia `monitors` ni `monitor_checks`

Restricciones:

- no usa Nmap
- no implementa escaneo agresivo
- no hace fingerprinting complejo
- no implementa SNMP real
- no crea monitores sin accion explicita del operador
- no se mezcla con `MonitorCheckScheduler`

## Decisiones Deliberadas del MVP

- scheduler simple en Python, no Celery
- notificaciones sin cola persistente
- panel web server-rendered con Jinja
- email texto plano
- un `chat_id` por canal Telegram
- un canal por regla de alerta
- reglas por evento y filtro opcional de severidad
