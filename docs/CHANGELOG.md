# CHANGELOG

## Etapa 26 - Control Anti-Flapping de Incidentes
- agregado control de ruido en `IncidentService` usando hysteresis sobre secuencias recientes de `check_results`
- apertura de incidente condicionada por `INCIDENT_OPEN_CONSECUTIVE_FAILURES`, con default operativo `3`
- resolucion de incidente condicionada por `INCIDENT_RESOLVE_CONSECUTIVE_UPS`, con default operativo `2`
- apertura basada en secuencias problematicas `down` o `degraded`
- cierre basado en secuencias consecutivas `up`
- mantenido maximo un incidente abierto por `monitor_check`
- mantenidas notificaciones solo en `incident_opened` e `incident_resolved`, reduciendo ruido por microcortes

## Etapa 25 - TCP Avanzado
- extendido el check type `tcp` con lectura opcional de banner inicial
- agregada validacion opcional de banner mediante `expected_banner` y `banner_match_mode`
- persistidos metadatos TCP en `check_results.config_json`: `port_used`, `banner_received`, `banner_expected` y `banner_matches`
- mantenida compatibilidad con TCP basico cuando no se configura banner esperado
- actualizadas vistas de resultados e historial para mostrar detalle TCP cuando existe

## Etapa 24 - Check Type TLS
- agregado soporte de check type `tls` para validar handshake TLS y certificados SSL/TLS sin modificar el comportamiento de `http`
- agregada migracion `d0e1f2a3b4c5_stage24_tls_check_type.py` con seed del tipo `tls`
- agregada columna `check_results.config_json` para persistir metadatos de resultado, usada inicialmente por TLS
- TLS obtiene expiracion, issuer, subject/SAN y calcula `days_remaining`
- TLS normaliza targets con esquema o path, extrae hostname y asume puerto 443 cuando no hay puerto explicito
- TLS valida cobertura del certificado sobre el hostname solicitado usando SAN y fallback a CN
- TLS registra `san_entries`, `hostname_checked`, `port_used`, `hostname_matches` y datos informativos de redirect HTTP -> HTTPS
- reglas TLS: `up` si certificado valido y faltan mas de 15 dias, `degraded` si faltan 15 dias o menos, `down` si expiro, es invalido o falla handshake/conexion
- agregado preset TLS certificado en formulario de Monitor Check con puerto 443 por defecto
- mostrados dias restantes TLS en vistas de resultados e historial de monitor_check cuando el dato existe

## Ajuste Operativo - Vista ICMP Dedicada
- agregada vista web `/icmp` separada del dashboard principal para diagnostico historico de checks ICMP
- agregado acceso desde navegacion Operacion para usuarios con permiso `view_monitoring`
- mostrados solo `monitor_checks` habilitados cuyo `check_type.code` es `icmp`
- reemplazada la grilla de tarjetas/filtros por selector simple de checks ICMP y panel diagnostico principal
- agregado grafico principal Chart.js por check seleccionado, basado en `check_results.response_time_ms`
- la linea del grafico se corta cuando un resultado queda `down` o no tiene `response_time_ms`, evitando unir artificialmente microcortes
- los resultados `degraded` o sobre umbral se marcan visualmente en ambar
- agregadas metricas superiores de estado actual, loss promedio 24h, loss maximo 24h y ultimo loss
- el loss mostrado es una lectura operativa derivada de la proporcion de resultados `down` en `check_results`, no una medicion ICMP avanzada de paquetes
- mantenida `/icmp/<id>` como compatibilidad, redirigiendo a `/icmp?check_id=<id>`
- mantenida la vista como lectura operativa basada en datos existentes, sin tocar scheduler ni logica de ejecucion

## Ajuste UX Operativo - HTTPS como Legacy Tecnico
- ocultado check type `https` del selector operativo normal de Monitor Checks
- removido preset visible `HTTPS basico` del formulario de Monitor Check para evitar sugerir un check type separado
- mantenido `http` como check type operativo para targets `http://...` y `https://...`
- filtrado `https` del selector de conversion desde Discovery para que el onboarding sugiera solo check types operativos validos
- conservado el catalogo tecnico sin borrar registros legacy de base de datos
- reforzados textos de ayuda para aclarar que HTTPS se monitorea con `check_type=http` y target `https://...`

## Ajuste UX Visual - Branding, Tema Dark y Acciones
- agregado soporte operativo de branding visual persistente desde base de datos mediante configuracion activa del sistema
- aplicado `app_name`, `logo_path`, `favicon_path` y `login_background_path` en templates principales con fallbacks seguros
- preparado directorio estatico `app/static/branding/` para logo, favicon y fondo de login sin implementar uploads web
- aplicado tema `dark_default` con paleta oscura/ambar, variables CSS globales y modo `light_basic` funcional
- refinado header/topbar con mayor presencia visual de marca, navegacion agrupada y usuario integrado sin email visible
- normalizada jerarquia tipografica global para titulos, textos secundarios, links, tablas, labels, `strong` y `b` en tema dark
- unificado sistema visual de botones globales (`primary`, `secondary`, `subtle`, `ghost`, `danger`, `small`)
- simplificadas acciones por fila eliminando `Mas` cuando solo exponia `Eliminar`
- movida accion `Eliminar` a pantallas de edicion para Monitors, Monitor Checks, Usuarios, Canales, Reglas, Check Types y Roles
- mantenida eliminacion directa en listados sin pantalla de edicion real, como Discovery Jobs, Discovery Results, Incidentes y Resultados
- ocultados `accent_primary` y `accent_secondary` del formulario de configuracion visual, conservando internamente los valores existentes
- agregada seccion operativa para interpretar Dashboard, Analisis operativo, Fallas e Incidentes en `docs/MONITORING_OPERATIONS.md`

## Ajuste Operativo - Discovery, Category Dashboard y Acciones por Fila
- endurecido `DiscoveryService` para evitar bloqueos largos dentro de la request web
- reducido limite de discovery web sincrono a 48 hosts por job
- reducido timeout TCP de discovery a una ventana agresiva para uso desde panel
- deshabilitada resolucion inversa DNS por defecto durante discovery para evitar bloqueos en `socket.gethostbyaddr`
- agregado escaneo concurrente controlado en memoria para discovery, manteniendo persistencia en el hilo principal
- agregado manejo defensivo para que fallos por host no tiren abajo el job completo ni el worker web
- agregado resumen de `monitors` por `category` en el dashboard, con conteo de monitors, checks y distribucion `up/degraded/down/unknown`
- mejorada visibilidad de `category` en listado y detalle de Monitors
- ampliado ancho util del layout principal de forma moderada para aprovechar mejor pantallas grandes
- normalizado patron inicial de acciones por fila para reducir ruido visual en listados
- aplicado patron visual en Monitors, Monitor Checks, Usuarios, Discovery, Canales, Reglas, Roles, Check Types, Incidentes y Resultados

## Etapa 22 - Clasificacion Operativa de Monitors
- agregado campo obligatorio `category` en `monitors`
- agregado conjunto controlado inicial de categorias: `web`, `api`, `database`, `network`, `server`, `printer` y `ap`
- agregada migracion con backfill de monitores existentes a `web`
- actualizado formulario de alta/edicion de Monitor con selector obligatorio de categoria
- mostrada categoria en listado y detalle de Monitors
- integrada categoria en conversion guiada desde discovery con defaults simples
- mantenido `monitor_type` como clasificacion tecnica existente y `category` como clasificacion operativa simple

## Etapa 21 - Ampliacion de Check Types y Operacion Guiada
- agregado soporte de check type `tcp` mediante conexion socket a `host:port`
- agregado soporte de check type `dns` mediante resolucion local de hostname
- extendido check HTTP con `expected_text`, `allowed_status_codes`, headers opcionales y timeout configurable
- mantenida compatibilidad con checks HTTP e ICMP existentes
- mantenida integracion de nuevos check types con `CheckExecutionService`, `IncidentService` y `NotificationService`
- agregado seed/migracion de tipos base `tcp` y `dns`
- actualizado formulario de `monitor_check` con selector claro y ayudas contextuales por tipo
- documentado que HTTPS se monitorea con check type `http` y target `https://...`
- agregado documento operativo `docs/MONITORING_OPERATIONS.md` con criterios de uso para HTTP, HTTPS, ICMP, TCP y DNS

## Ajuste UX - Navegacion, Dashboard y Alert Rules
- reorganizado el header principal como barra compacta con dropdowns por grupo: Operacion, Analisis y Configuracion
- movido `Discovery` al grupo Operacion y `Check Types` al grupo Configuracion visible solo para admin
- ajustados los dropdowns del menu para desplegar por hover/focus y ocultarse al salir del grupo
- ocultado el email del usuario en cabecera; el nombre queda visible y la accion `Salir` queda en dropdown de usuario
- normalizada la estetica de botones de accion en formularios, listados, menus y submenus con colores suaves, tamanos consistentes y alineacion uniforme
- mejorado el dashboard operativo con tarjetas metricas mas limpias, paneles consistentes y tablas compactas
- corregida la presentacion de `Tendencia reciente` para distinguir resultados reales disponibles del limite interno de muestra
- agregado alta conjunta de `alert_rules` desde un unico formulario, permitiendo crear reglas para `incident_opened`, `incident_resolved` o ambos eventos sin cambiar el modelo backend
- mantenida la edicion de alert rules como operacion individual por regla para preservar compatibilidad con el modelo actual
- agregada guia operativa `docs/MONITORING_OPERATIONS.md` para carga diaria de Monitors y Monitor Checks desde el panel

## Ajuste UX - Catalogo Tecnico de Check Types
- restringido el catalogo `check_types` a administracion avanzada mediante capacidad `manage_check_types`
- ocultado el menu `Check Types` para roles no admin
- reforzados mensajes en listado/formulario para aclarar que los tipos base ya existen y que el flujo normal es crear/editar `monitor_checks`
- aclarado en el formulario de `monitor_check` que HTTPS se usa seleccionando `http` con target `https://...`
- documentada como evolucion recomendada la incorporacion futura de un flag `is_system` para proteger tipos base

## Etapa 20 - Endurecimiento de Despliegue y Runtime de Produccion
- agregado `gunicorn` como runtime WSGI de produccion para la aplicacion web
- agregado `scripts/start_web.sh` para levantar la web con `gunicorn run:app`
- agregado `scripts/start_scheduler.sh` para levantar el scheduler como proceso separado
- agregadas variables operativas `WEB_CONCURRENCY`, `GUNICORN_BIND`, `GUNICORN_ACCESS_LOG`, `GUNICORN_ERROR_LOG`, `LOG_MAX_BYTES` y `LOG_BACKUP_COUNT`
- mejorado logging a archivo con rotacion basica mediante `RotatingFileHandler`
- ajustadas plantillas systemd para usar scripts de arranque, `FLASK_ENV=production`, `EnvironmentFile` externo opcional y `Restart=always`
- documentado procedimiento de arranque, reinicio, logs, migraciones y actualizacion operativa
- mantenido `python run.py` como modo de desarrollo sin reemplazarlo por el runtime de produccion
- validado en laboratorio local WSL con unidades instaladas en `/etc/systemd/system/` y adaptadas al entorno local, sin modificar las plantillas genericas del repo
- confirmado `netpulse-web.service` ejecutando la web con Gunicorn bajo systemd
- confirmado `netpulse-scheduler.service` ejecutando el scheduler como proceso separado bajo systemd
- confirmado que dejar procesos manuales en paralelo con systemd genera conflicto operativo, especialmente en web por competencia de puerto/runtime
- aclarado que la validacion corresponde a runtime persistente de laboratorio y no a paquete instalable final ni despliegue definitivo en servidor

## Etapa 1 - Fundacion Flask y Base de Datos
- agregado proyecto Flask con factory de aplicacion y archivo `run.py`
- agregado SQLAlchemy, Flask-Migrate y configuracion por variables de entorno
- agregado modelo base con timestamps
- agregado esquema inicial de seguridad, monitoreo y alerting

## Etapa 2 - Seguridad y Usuarios
- agregado CRUD de roles y usuarios
- agregado autenticacion basica para panel web
- agregado hashing de passwords mediante Werkzeug
- agregado script `scripts/ensure_web_admin.py` para crear o reutilizar usuario administrador

## Etapa 3 - Configuracion de Monitoreo
- agregado CRUD de `check_types`
- agregado CRUD de `monitors`
- agregado CRUD de `monitor_checks`
- agregado validacion funcional con `scripts/test_stage3.py`
- mejorado soporte de configuracion por UI y API para entidades operativas de monitoreo

## Etapa 4 - Ejecucion Manual de Checks
- agregado `CheckExecutionService`
- agregado ejecucion manual por `POST /api/monitor-checks/<id>/execute`
- agregado soporte inicial de checks HTTP
- agregado persistencia append-only de `check_results`
- agregado cache de estado en `monitor_checks`
- agregado validacion funcional con `scripts/test_stage4.py`

## Etapa 5 - Incidentes Automaticos
- agregado `IncidentService`
- agregado apertura automatica de incidentes para estados `down` y `degraded`
- agregado resolucion automatica al volver a `up`
- agregado maximo un incidente abierto por `monitor_check`
- agregado endpoints de consulta de incidentes
- agregado validacion funcional con `scripts/test_stage5.py`

## Etapa 6 - Panel Web MVP
- agregado login web con sesiones Flask
- agregado dashboard operativo
- agregado pantallas para `monitors`, `monitor_checks`, `check_results` e `incidents`
- agregado ejecucion manual de checks desde el panel web
- agregado mensajes flash y templates HTML basicos

## Etapa 7 - Endurecimiento Operativo y Pruebas
- agregado manejo de errores de dominio con `ValidationError`, `NotFoundError` y `ConflictError`
- agregado tests para API, servicios, scheduler y web
- corregidos casos de borrado con relaciones en uso
- mejorado rollback de sesiones de base de datos ante errores de persistencia

## Etapa 8 - Configuracion Operativa desde UI
- agregado alta, edicion y borrado web de `check_types`
- agregado alta, edicion y borrado web de `monitors`
- agregado alta, edicion y borrado web de `monitor_checks`
- agregado formularios con presets y ayudas para HTTP e ICMP
- mejorada la operacion diaria sin depender de scripts de prueba

## Etapa 9 - Scheduler e ICMP
- agregado scheduler simple en `app/scheduler/runner.py`
- agregado script `scripts/run_scheduler.py`
- agregado loop periodico basado en `interval_seconds` y `last_result_at`
- agregado proteccion contra ejecucion duplicada del mismo check dentro del proceso scheduler
- agregado soporte ICMP mediante el binario local `ping`
- mejorada actualizacion de `current_execution_status`, `current_operational_state` y contadores de fallas/degradacion

## Etapa 10 - Webhooks
- agregado modelo operativo de `notification_channels` y `alert_rules`
- agregado evento `incident_opened`
- agregado evento `incident_resolved`
- agregado envio webhook por `POST` con JSON y `Content-Type: application/json`
- corregido envio para evitar GET sin cuerpo
- agregado logging claro de envio, status y error
- agregado validacion de payload minimo antes de enviar

## Etapa 11 - Telegram
- agregado tipo de canal `telegram`
- agregado migracion para extender enum PostgreSQL `channel_type` con `TELEGRAM`
- agregado envio a Telegram Bot API usando `requests`
- agregado formato de mensajes para incidente abierto y resuelto
- corregido logging para no exponer el token del bot en la URL
- documentado uso de BotFather y obtencion de `chat_id`

## Etapa 12 - Email SMTP
- habilitado tipo de canal `email`
- agregado envio SMTP con `smtplib` y `EmailMessage`
- agregado soporte de TLS, autenticacion opcional, remitente y multiples destinatarios
- agregado formulario web para configuracion SMTP
- agregado documentacion para Gmail y Office365
- agregado manejo de errores SMTP sin romper el flujo principal de ejecucion del check

## Etapa 13 - Discovery Asistido
- agregado modelo operativo `discovery_jobs`
- agregado modelo operativo `discovery_results`
- agregado servicio `DiscoveryService`
- agregado discovery sincrono y conservador para IP, CIDR pequeno o rango simple
- agregado ping ICMP para reachability
- agregado prueba TCP simple a puertos `80`, `443`, `22`, `3389`, `445` y `161`
- agregado placeholder de deteccion SNMP por puerto `161`, sin implementar SNMP real
- agregado sugerencia de `monitor_type`
- agregado sugerencia multiple `suggested_check_types` para preparar discovery a futuros check_types
- cambiado onboarding desde discovery a conversion guiada: el operador decide crear solo `monitor` o `monitor + monitor_check`
- agregado formulario de conversion de hallazgos con seleccion explicita de `check_type`
- agregado defaults extensibles por tipo de check para `http`, `icmp` y futuros check_types
- agregado `discovery_results.status` para ciclo de vida basico de hallazgos
- agregado borrado de `discovery_results` individuales sin eliminar monitores convertidos
- agregado borrado de `discovery_jobs` completos con sus resultados sin afectar monitoreo activo
- agregado logging de eliminacion de discovery jobs y results
- agregado API minima de discovery
- agregado UI minima para listar jobs, lanzar discovery, revisar resultados y convertir hallazgos
- corregido flujo operativo para que monitores deshabilitados no sean ejecutados por scheduler ni ejecucion directa
- mejorado borrado de monitores y monitor_checks para limpiar resultados e incidentes asociados durante el retiro operativo
- documentado que discovery no usa Nmap, no escanea agresivamente y no crea monitores sin confirmacion

## Etapa 14 - Observabilidad Operativa
- agregado `ObservabilityService` para metricas agregadas de lectura
- agregado resumen de dashboard con monitors, monitor_checks, checks activos e incidentes
- agregado conteo actual por estados `up`, `degraded`, `down` y `unknown`
- agregado uptime aproximado basado en proporcion de resultados recientes
- agregado ranking de checks con peor estado actual
- agregado ranking de checks con mas fallas recientes
- agregado panel de incidentes abiertos recientes y resultados relevantes recientes
- agregado detalle web de monitor con distribucion de checks y uptime agregado
- agregado detalle web de monitor_check con historial reciente y distribucion de estados
- agregado API `GET /api/dashboard/summary`
- agregado API `GET /api/monitor-checks/<id>/stats`
- agregado API `GET /api/monitors/<id>/stats`
- documentado que el uptime es aproximado y no representa SLA exacto

## Etapa 15 - Seguridad Operativa y Secretos
- agregado helper `redact_sensitive_config` para ocultar secretos en configuraciones serializadas
- agregado helper `merge_sensitive_config` para conservar secretos existentes si quedan vacios o redactados en edicion
- redactados `bot_token`, passwords SMTP y headers sensibles como `Authorization`, `X-Api-Key` y claves con `token`, `secret` o `password`
- actualizado formulario de notification channels para no reimprimir tokens ni passwords en edicion
- actualizado servicio de notification channels para no exponer `raw_config_json` en lecturas publicas/API
- agregado logging con URLs y errores redactados para webhook, Telegram y email
- mantenidas validaciones minimas de Telegram, email y webhook sin filtrar secretos en errores
- documentado que los secretos siguen almacenados en base de datos y no existe Vault/KMS en esta etapa

## Etapa 16 - Analisis de Fallos y Patrones Operativos
- agregado `AnalyticsService` para analisis simple sobre `check_results` e `incidents`
- agregadas ventanas operativas `24h` y `7d`
- agregado ranking de checks mas inestables por fallas recientes e incidentes
- agregado ranking de monitores con mas incidentes
- agregado calculo de tiempo medio de recuperacion sobre incidentes resueltos
- agregada deteccion de reincidencia de checks y monitores con multiples incidentes
- agregada vista web `/analytics`
- agregados endpoints `GET /api/analytics/summary`, `GET /api/analytics/unstable-checks`, `GET /api/analytics/incidents` y `GET /api/analytics/recovery`
- agregados mensajes claros cuando no hay datos suficientes para rankings o recuperacion
- documentado que el analisis no es BI complejo ni SLA formal

## Etapa 17 - Runtime Operativo y Visibilidad de Actividad
- agregado logging a archivo configurable mediante `LOG_FILE`
- agregado `ActivityService` para lectura resumida de actividad operativa y logs recientes sanitizados
- agregada vista web `/activity` para usuarios autenticados con eventos recientes de checks, incidentes y discovery
- agregada vista web `/logs` restringida a administradores
- agregado helper simple de autorizacion admin basado en `user.role.code == "admin"`
- agregado filtro simple y limite de lineas para logs tecnicos
- agregada redaccion basica de tokens, passwords y secretos al renderizar logs desde el panel
- agregado `deploy/systemd/netpulse-web.service` como plantilla de servicio web
- agregado `deploy/systemd/netpulse-scheduler.service` como plantilla de servicio scheduler
- documentada la diferencia entre Activity y Logs tecnicos, sus accesos y limitaciones

## Etapa 18 - Administracion de Usuarios, Roles y Acceso Basico
- formalizados roles base `viewer`, `operator` y `admin`
- agregado mapa central de capacidades por rol en `authorization_service.py`
- agregado seed idempotente de roles base mediante `RoleService.ensure_base_roles`
- actualizado `scripts/ensure_web_admin.py` para asegurar roles base antes de crear/reutilizar admin
- agregado panel web `/users` para listar, crear, editar, activar/desactivar usuarios, cambiar rol y cambiar password
- agregado panel web `/roles` para listar, crear y editar roles
- protegidos roles de sistema para impedir borrado accidental y cambio de codigo
- agregado enforcement centralizado por endpoint web mediante capacidades
- agregado enforcement basico en endpoints API sensibles usando sesion y rol
- ocultadas acciones de alta, edicion, borrado y ejecucion cuando el rol no tiene capacidad
- documentado que no existen permisos por usuario ni matriz granular de permisos todavia

## Etapa 19 - Auditoria Basica y Eliminacion Controlada de Usuarios
- agregada tabla `audit_logs`
- agregado `AuditService` para registrar y listar eventos recientes
- agregado `created_by_user_id` nullable en `discovery_jobs` para trazabilidad de jobs nuevos
- agregado endpoint web `/audit` restringido a admin
- agregado endpoint API `GET /api/audit/recent`
- agregado criterio de elegibilidad de borrado de usuarios en `UserService`
- bloqueado borrado de usuarios con actividad operativa relevante
- agregado boton `Eliminar` solo para usuarios sin actividad registrada
- agregada auditoria best-effort para acciones relevantes de usuarios, roles, monitores, discovery, canales y reglas
- documentado que la auditoria actual no es exhaustiva ni reemplaza un sistema formal de auditoria/SIEM
