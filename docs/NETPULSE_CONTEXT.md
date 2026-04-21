# NetPulse Core - Contexto del Proyecto

## Objetivo

NetPulse Core es el nucleo MVP de una plataforma de monitoreo. Su objetivo actual es permitir configurar checks, ejecutarlos manualmente o por scheduler, persistir resultados, gestionar incidentes automaticamente y notificar eventos por multiples canales.

## Estado Actual Validado

El sistema esta en estado funcional completo MVP+.

Capacidades validadas:

- CRUD de `roles` y `users`
- roles base `viewer`, `operator` y `admin`
- panel web de administracion de usuarios y roles
- enforcement basico por rol en vistas web y endpoints API sensibles
- eliminacion controlada de usuarios sin actividad operativa
- auditoria basica de acciones administrativas y operativas relevantes
- catalogo tecnico de `check_types` reservado a administracion avanzada
- CRUD de `monitors`
- clasificacion operativa obligatoria de monitors mediante `category`
- CRUD de `monitor_checks`
- ejecucion manual de checks desde API y panel web
- scheduler simple operativo con polling por `interval_seconds`
- checks HTTP operativos con status flexible, headers opcionales, `expected_text` y timeout configurable
- HTTPS se monitorea operativamente con `check_type=http` y target `https://...`; `https` separado queda fuera del flujo normal
- checks ICMP operativos mediante `ping`
- checks TCP operativos mediante socket a `host:port`, con lectura opcional de banner y validacion simple
- checks DNS operativos mediante resolver local del servidor
- checks TLS operativos para handshake, validez de certificado, cobertura SAN/CN del hostname y dias restantes hasta expiracion
- persistencia de `check_results`
- cache de estado actual en `monitor_checks`
- apertura automatica de incidentes en `down` o `degraded` con confirmacion por secuencia de resultados
- cierre automatico de incidentes al volver a `up` con confirmacion por multiples resultados consecutivos
- eventos `incident_opened` e `incident_resolved`
- `alert_rules` operativas
- alta web de alert rules con seleccion de `incident_opened`, `incident_resolved` o ambos eventos desde un unico formulario
- `notification_channels` operativos
- notificaciones webhook por POST JSON
- notificaciones Telegram via Bot API
- notificaciones email via SMTP
- discovery asistido operativo para onboarding de activos
- conversion manual de hallazgos a monitores y monitor_checks
- observabilidad operativa con metricas agregadas y uptime aproximado
- dashboard enriquecido con checks problematicos, tendencia reciente, resumen por categoria, incidentes abiertos y presentacion clara de resultados disponibles
- vista operativa `/icmp` separada del dashboard para diagnostico historico de checks ICMP habilitados, con selector de dispositivo y grafico principal de latencia/microcortes
- analisis operativo de fallas, incidentes, recuperacion y reincidencia
- hardening basico de secretos en notification channels
- runtime operativo documentado para web con Gunicorn y scheduler como proceso separado
- scripts de arranque `scripts/start_web.sh` y `scripts/start_scheduler.sh`
- plantillas systemd con reinicio persistente para web y scheduler
- validacion operativa en laboratorio WSL con `netpulse-web.service` y `netpulse-scheduler.service` activos bajo systemd
- logging a archivo con rotacion basica
- vista `/activity` para actividad operativa reciente
- vista `/logs` restringida a administradores para log tecnico reciente
- configuracion visual persistente en base de datos para branding/apariencia basica
- pantalla admin `/settings/branding` para editar nombre, rutas de assets, favicon, fondo de login y modo visual
- assets de branding consumidos desde rutas estaticas como `/static/branding/...`, sin uploads web todavia
- tema `dark_default` aplicado con paleta oscura/ambar y variables CSS globales
- header compacto con navegacion agrupada en dropdowns por Operacion, Analisis y Configuracion
- botones y acciones normalizados visualmente para formularios, listados, menus y submenus
- acciones por fila simplificadas: `Eliminar` queda en la pantalla de edicion cuando la entidad tiene formulario de edicion real
- layout principal ampliado moderadamente para aprovechar mejor pantallas grandes sin usar full-width agresivo
- guia operativa `docs/MONITORING_OPERATIONS.md` para carga diaria de Monitors y Monitor Checks, lectura de Dashboard y Analisis operativo
- panel web funcional para operacion basica

## Planos del Sistema

### Configuration Plane

Incluye las entidades que definen que se monitorea y como:

- `check_types`
- `monitors`
- `monitors.category` para clasificacion operativa simple
- `monitor_checks`
- `notification_channels`
- `alert_rules`
- `discovery_jobs`
- `discovery_results`
- `app_settings` para branding/apariencia basica persistente

### Execution Plane

Activo.

Incluye:

- `CheckExecutionService`
- ejecucion manual por API y panel web
- scheduler simple en `MonitorCheckScheduler`
- runner `scripts/run_scheduler.py`
- checks HTTP
- checks ICMP
- checks TCP
- checks DNS
- checks TLS
- lectura opcional de banner TCP con validacion por `expected_banner`
- actualizacion de cache en `monitor_checks`
- discovery asistido sincrono para scopes pequenos, con limite conservador y timeouts agresivos para evitar bloqueo del worker web

### Observability Plane

Activo.

Incluye:

- `check_results`
- listados de resultados
- dashboard web
- navegacion web agrupada por Operacion, Analisis y Configuracion
- branding visual persistente aplicado desde `AppSettingsService`
- `ObservabilityService`
- `AnalyticsService`
- `ActivityService`
- resumen agregado por dashboard y API
- uptime aproximado por proporcion de estados recientes
- tendencia reciente basada en una muestra limitada de `check_results`; la UI muestra si se usaron todos los resultados disponibles o si se alcanzo el limite interno
- resumen de monitors por `category` con conteo de monitors, checks y estados actuales
- vista ICMP diagnostica con selector de checks habilitados, grafico Chart.js principal por `response_time_ms`, cortes visibles en `down`, marca ambar para `degraded` y metricas de loss 24h derivadas de resultados `down`
- rankings simples de checks inestables y monitores con mas incidentes
- recuperacion promedio sobre incidentes resueltos
- reincidencia de checks/monitores en ventanas `24h` y `7d`
- detalle operativo por `monitor` y `monitor_check`
- incidentes abiertos y resueltos
- logs de ejecucion, scheduler y notificaciones
- actividad operativa reciente desde `/activity`
- log tecnico reciente desde `/logs`, solo admin
- hallazgos de discovery para trazabilidad de onboarding

### Runtime Plane

Activo en alcance basico.

Incluye:

- configuracion externa por variables de entorno y `.env` opcional
- configuracion de `LOG_FILE`
- rotacion basica con `LOG_MAX_BYTES` y `LOG_BACKUP_COUNT`
- runtime web de produccion con Gunicorn sobre `run:app`
- scripts `scripts/start_web.sh` y `scripts/start_scheduler.sh`
- plantillas systemd en `deploy/systemd/`
- servicio web `netpulse-web.service`
- servicio scheduler `netpulse-scheduler.service`
- comandos documentados para arranque, reinicio y estado
- validacion en laboratorio local WSL con units instaladas en `/etc/systemd/system/` y adaptadas al entorno local sin cambiar las plantillas del repo

### Alerting Plane

Activo y multicanal.

Incluye:

- `NotificationService`
- `NotificationChannelService`
- `AlertRuleService`
- formulario web de alta conjunta que crea una o dos reglas internas segun eventos seleccionados
- webhook
- Telegram
- email SMTP

### Security Hardening Plane

Activo en alcance basico.

Incluye:

- roles base `viewer`, `operator` y `admin`
- politicas simples por capacidad en codigo
- administracion web de usuarios y roles
- elegibilidad de borrado de usuarios basada en actividad historica
- vista `/audit` solo admin
- proteccion de `/logs`, canales de notificacion, alert rules, usuarios y roles para `admin`
- acceso `operator` a operacion tecnica de monitoreo y discovery
- acceso `viewer` a observacion operativa sin acciones de mutacion
- redaccion de secretos en configuraciones serializadas
- formularios de notification channels sin reimpresion de tokens/passwords
- conservacion de secretos existentes cuando quedan vacios en edicion
- redaccion de URLs y errores en logs de notificaciones

## Flujo Validado

1. El usuario configura `check_type`, `monitor` y `monitor_check`.
2. El usuario ejecuta manualmente o el scheduler detecta un check vencido.
3. `CheckExecutionService` ejecuta HTTP, ICMP, TCP, DNS o TLS segun el `check_type`.
4. Se crea un `check_result`.
5. Se actualiza el estado cacheado del `monitor_check`.
6. `IncidentService` abre o cierra incidente segun `operational_state` y la secuencia reciente de resultados del mismo `monitor_check`.
7. Si hay evento de incidente, `NotificationService` evalua `alert_rules`.
8. Se envian notificaciones a los `notification_channels` habilitados.

Flujo de alert rules desde UI:

1. El administrador elige canal y filtro de severidad opcional.
2. Selecciona `incident_opened`, `incident_resolved` o ambos eventos.
3. Si selecciona ambos, el panel crea dos `alert_rules` internas separadas, una por evento.
4. La edicion posterior sigue siendo individual por regla para mantener compatibilidad con el modelo actual.

Flujo de discovery:

1. El operador lanza un `discovery_job` con una IP, CIDR pequeno o rango simple.
2. `DiscoveryService` ejecuta ping y pruebas TCP a puertos comunes.
3. Se guardan `discovery_results`.
4. El operador revisa los hallazgos.
5. El sistema muestra `suggested_monitor_type` y una lista `suggested_check_types`.
6. El operador confirma nombre, `monitor_type`, `target` y si quiere crear solo `monitor` o tambien `monitor_check`.
7. Si crea `monitor_check`, el operador elige explicitamente el `check_type` entre sugeridos o existentes.
8. El sistema registra `converted_to_monitor_id` y el activo queda listo para el flujo normal de monitoreo.
9. El operador puede eliminar `discovery_results` o `discovery_jobs` para limpiar evidencia de discovery sin eliminar monitores convertidos.

## Proximo Paso Inmediato

Ya no corresponde continuar desde etapa 3. El sistema esta listo para uso MVP+ y la siguiente decision debe ser de producto/operacion.

Opciones razonables:

- auditoria de seguridad del panel
- empaquetado de despliegue futuro, por ejemplo `.deb` o Docker si se decide ese camino
- colas/reintentos para notificaciones
- alert_rules mas expresivas
- UI con estado en tiempo real
- permisos granulares por rol si el producto lo requiere
- discovery runner asincronico o con control de concurrencia si se necesita ampliar alcance

## Limitaciones Conocidas

- el scheduler corre en un proceso simple, no distribuido
- la supresion de ruido en incidentes depende de umbrales configurables y de la secuencia reciente de `check_results`; no es correlacion avanzada ni deduplicacion entre checks distintos
- systemd y Gunicorn quedan como base de produccion, pero no hay paquete instalable ni Docker todavia
- la validacion actual de systemd corresponde a laboratorio local WSL; no representa todavia un despliegue definitivo en servidor
- no se deben dejar procesos manuales paralelos a systemd; en la web puede producir conflicto por competencia de puerto/runtime
- no hay cola persistente de notificaciones ni reintentos diferidos
- email es texto plano
- Telegram soporta un `chat_id` por canal
- webhook depende de disponibilidad de red del servidor
- ICMP depende del binario local `ping`
- discovery es sincrono y limitado a 48 hosts por job desde el panel web
- discovery evita reverse DNS por defecto y usa timeouts agresivos para reducir riesgo de `WORKER TIMEOUT` en Gunicorn
- discovery sugiere checks pero no los impone; la conversion requiere decision del operador
- discovery puede limpiarse operativamente sin afectar el modelo principal de monitoreo
- discovery no usa Nmap, no hace fingerprinting y no implementa SNMP real
- uptime operativo es una aproximacion basada en resultados recientes; no es SLA exacto por tiempo calendario
- el dashboard usa un limite interno para tendencia reciente; si no se alcanza el limite, muestra solo la cantidad real de resultados disponibles
- analisis operativo usa ventanas simples `24h` y `7d`; no es BI ni SLA formal
- `/activity` es una vista resumida y no reemplaza auditoria formal
- `/logs` lee lineas recientes del archivo configurado; no es Kibana, SIEM ni visor historico completo
- el acceso se basa en roles simples y capacidades en codigo, sin permisos por usuario ni matriz RBAC granular
- la eliminacion de usuarios solo aplica si no tienen actividad relevante; usuarios con historial deben desactivarse
- la auditoria actual cubre eventos relevantes seleccionados, no todas las lecturas ni cambios internos de bajo nivel
- las credenciales de canales se guardan en `config_json`; se redactan en UI/API/logs, pero deben protegerse con controles operativos de base de datos, backups y acceso al panel
- no hay Vault, KMS ni cifrado fuerte por campo en esta etapa
