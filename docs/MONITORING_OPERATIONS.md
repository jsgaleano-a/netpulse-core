# Guia Operativa de Monitoreo

Esta guia resume como cargar `Monitors` y `Monitor Checks` desde el panel web sin confundir el recurso monitoreado con la forma de validarlo.

## Navegacion y acciones del panel

El menu superior esta agrupado por areas operativas:

- `Operacion`: dashboard, monitors, monitor checks, incidentes, resultados y discovery.
- `Analisis`: analisis operativo, actividad, logs y auditoria segun permisos.
- `Configuracion`: canales, reglas, usuarios, roles, branding y catalogo tecnico segun permisos.

Regla practica de acciones:

- en listados, usa la accion contextual principal si existe, por ejemplo `Ejecutar`, `Agregar check` o `Ver resultados`
- usa `Editar` para entrar al formulario completo de una entidad
- usa `Eliminar` desde la pantalla de edicion cuando la entidad tiene edicion real
- en vistas sin edicion real, como resultados o discovery results, `Eliminar` puede aparecer directamente en el listado

## Monitor vs Monitor Check

Un `Monitor` es el recurso base que queres observar.

Ejemplos:

- `https://portal.example.com`
- `192.168.1.10`
- `db01.internal`
- `example.com`

Un `Monitor Check` es la prueba concreta que se ejecuta sobre ese recurso.

Ejemplos:

- HTTP a `/health`
- ICMP ping
- TCP al puerto `5432`
- DNS resolution de `example.com`

Regla practica: primero carga el recurso como `Monitor`, despues crea uno o mas `Monitor Checks` para validar disponibilidad o comportamiento.

## Category del Monitor

`category` es una clasificacion operativa obligatoria del Monitor. Sirve para ordenar la vista diaria y alimentar el resumen por categoria del dashboard.

Categorias disponibles:

- `web`: sitios web, portales o frontends.
- `api`: APIs HTTP/HTTPS o endpoints de integracion.
- `database`: bases de datos o servicios de datos.
- `network`: routers, switches, firewalls u otros dispositivos de red.
- `server`: servidores generales, VMs o hosts.
- `printer`: impresoras.
- `ap`: access points Wi-Fi.

Regla practica: elegi la categoria segun el recurso que representa el Monitor, no segun el Check Type. Por ejemplo, una API puede tener check HTTP y categoria `api`; un servidor puede tener check ICMP y categoria `server`; un switch puede tener check ICMP o TCP y categoria `network`.

## Elegir Check Type

Usa el selector de `Check Type` en el formulario de `Monitor Check`.

- `http`: valida HTTP y HTTPS.
- `icmp`: valida ping basico contra IP o hostname.
- `tcp`: valida que un puerto TCP acepte conexion y puede leer banner inicial si el servicio lo expone.
- `dns`: valida que un hostname resuelva a IP.
- `tls`: valida handshake TLS, certificado y dias restantes hasta expiracion.

No uses un check type `https` separado. HTTPS se monitorea con `check_type=http` y un `target` que empiece con `https://`.

No crees un nuevo `Check Type` para operar monitoreo normal. El catalogo `Check Types` es administrativo.

## Campos Importantes

`target`: valor base del Monitor. Debe representar el recurso.

- HTTP/HTTPS: URL completa con esquema, por ejemplo `https://portal.example.com`.
- ICMP/TCP/TLS: IP o hostname, por ejemplo `192.168.1.10` o `db01.internal`.
- DNS: dominio o hostname, por ejemplo `example.com`.

`path`: solo aplica a HTTP. Es la ruta dentro del target.

- Correcto: `/health`
- Incorrecto: `https://portal.example.com/health`

`expected_status_code`: status HTTP unico esperado, por ejemplo `200`.

`allowed_status_codes`: politica flexible HTTP. Usalo si aceptas varios status o rangos.

- Ejemplo: `200-299`
- Ejemplo: `200, 204, 301, 302`

`timeout_seconds`: tiempo maximo de espera antes de marcar timeout.

- HTTP: `5` a `10` suele ser razonable.
- ICMP: `3` suele ser suficiente.
- TCP: `3` a `5` suele ser razonable.
- DNS: `5` suele ser razonable.
- TLS: `5` suele ser razonable.

`port`: requerido para TCP. Recomendado para TLS si no usas el puerto default `443`. Opcional/referencial para HTTP.

- HTTP: `80`
- HTTPS: `443`
- PostgreSQL: `5432`
- RDP: `3389`
- SMB: `445`

`hostname`: opcional para DNS dentro de `config_json`. Si no se informa, DNS usa el `target` del Monitor.

`expected_banner`: opcional para TCP. Permite validar que el banner recibido contenga o coincida exactamente con un valor esperado.

`banner_match_mode`: opcional para TCP cuando usas `expected_banner`.

- `contains`: el banner puede incluir el texto esperado en cualquier parte.
- `exact`: el banner debe coincidir exactamente.

## Ejemplos Correctos

### HTTP sobre `http://`

Monitor:

- `target`: `http://app01.internal`

Monitor Check:

- `check_type`: `http`
- `path`: `/health`
- `expected_status_code`: `200`
- `timeout_seconds`: `5`

Resultado esperado: el check queda `up` si `http://app01.internal/health` responde `200`.

### HTTPS usando Check Type `http`

Monitor:

- `target`: `https://portal.example.com`

Monitor Check:

- `check_type`: `http`
- `path`: `/login`
- `allowed_status_codes`: `200-299, 301, 302`
- `timeout_seconds`: `10`

Resultado esperado: HTTPS no requiere un check type separado. Se usa `http` con target `https://...`.

### ICMP

Monitor:

- `target`: `192.168.1.1`

Monitor Check:

- `check_type`: `icmp`
- `timeout_seconds`: `3`

Resultado esperado: queda `up` si el host responde ping.

### TCP

Monitor:

- `target`: `db01.internal`

Monitor Check:

- `check_type`: `tcp`
- `port`: `5432`
- `timeout_seconds`: `5`

Resultado esperado: queda `up` si el puerto TCP acepta conexion.

TCP avanzado con validacion de banner:

Monitor:

- `target`: `smtp.example.com`

Monitor Check:

- `check_type`: `tcp`
- `port`: `25`
- `timeout_seconds`: `5`
- `config_json`: `{"expected_banner": "ESMTP", "banner_match_mode": "contains"}`

Resultado esperado:

- queda `up` si la conexion TCP abre y el banner coincide, cuando se configuró `expected_banner`
- queda `degraded` si la conexion abre pero la latencia supera el umbral del check
- queda `down` si la conexion falla, hace timeout o el banner esperado no coincide

Notas operativas TCP:

- si no configuras `expected_banner`, TCP valida solo conectividad al puerto
- si el servicio no entrega banner inicial, `banner_received` puede quedar vacio y eso es normal
- usa validacion de banner solo cuando el servicio realmente expone una firma inicial util

### DNS

Monitor:

- `target`: `example.com`

Monitor Check:

- `check_type`: `dns`
- `timeout_seconds`: `5`
- `config_json`: `{"hostname": "example.com"}`

Resultado esperado: queda `up` si el resolver del servidor obtiene una o mas IPs.

### TLS

Monitor:

- `target`: `https://portal.example.com`

Monitor Check:

- `check_type`: `tls`
- `port`: `443`
- `timeout_seconds`: `5`
- `config_json`: `{"port": 443, "timeout_seconds": 5}`

Resultado esperado: queda `up` si el certificado es valido y faltan mas de 15 dias para vencer; queda `degraded` si faltan 15 dias o menos; queda `down` si el certificado es invalido, expiro o falla el handshake.

Notas operativas:

- puedes cargar el Monitor como dominio simple o URL, por ejemplo `portal.example.com` o `https://portal.example.com/login`
- TLS extrae el hostname y usa puerto `443` si no se informa otro
- el certificado debe cubrir el hostname solicitado mediante SAN o CN
- si `portal.example.com` y `www.portal.example.com` usan certificados distintos, crea checks separados para cada hostname relevante
- la deteccion de redireccion `http://host` hacia `https://host` queda como dato informativo del resultado, pero no reemplaza la validacion TLS

## Criterio Practico

Monitorea por URL publica cuando:

- queres validar experiencia externa o endpoint web real
- importa el status HTTP
- importa el contenido de respuesta con `expected_text`

Monitorea por TCP host:port cuando:

- queres validar que un servicio escucha en un puerto
- no hay endpoint HTTP disponible
- queres validar conectividad a base de datos, RDP, SMB u otro servicio TCP
- queres capturar y validar un banner simple sin implementar un check especifico de protocolo

Usa DNS cuando:

- queres detectar fallos de resolucion de nombres
- el servicio depende de un hostname critico
- necesitas distinguir problema DNS de problema HTTP/TCP

Usa TLS cuando:

- queres controlar vencimiento de certificados SSL/TLS
- necesitas separar disponibilidad HTTP de salud del certificado
- queres alertar antes del vencimiento operativo del certificado

Usa ICMP cuando:

- queres una senal basica de reachability
- el host permite ping
- no necesitas validar un servicio especifico

Caso API protegida (401 esperado):

- check_type: http
- target: https://api.example.com
- path: /
- expected_status_code: 401

Resultado esperado: UP si responde 401.

## Errores Comunes

Error: crear un nuevo `Check Type` para HTTPS.

Correccion: usa `check_type=http` con `target=https://...`.

Error: poner la URL completa en `path`.

Correccion: deja la URL base en `target` y usa solo la ruta en `path`.

Error: usar `expected_status_code=200` cuando el sitio redirige.

Correccion: usa `allowed_status_codes=200-299, 301, 302`.

Error: crear un TCP check sin `port`.

Correccion: informa el puerto en el campo `port` o en `config_json.port`.

Error: usar DNS para validar que una web funciona.

Correccion: DNS solo valida resolucion. Para validar la web usa `http`.

Error: usar HTTP para controlar vencimiento de certificado.

Correccion: usa `check_type=tls`; HTTP valida respuesta web, TLS valida certificado.

Error: cargar un target TLS como `https://host/...` y pensar que falla por el esquema.

Correccion: TLS normaliza la entrada y extrae hostname automaticamente. Puedes cargar dominio simple o URL; si no informas puerto, usa `443`.

Error: esperar que un TCP con `expected_banner` funcione sobre servicios que no envian banner inicial.

Correccion: usa `expected_banner` solo en servicios que exponen banner espontaneo. Si solo necesitas validar puerto, deja TCP sin banner esperado.

Error: dejar procesos duplicados o checks duplicados sobre el mismo recurso sin necesidad.

Correccion: crea checks separados solo si aportan senales distintas, por ejemplo HTTP para aplicacion y TCP para puerto de base de datos.

Error: usar ICMP como unica senal de disponibilidad de una aplicacion.

Correccion: ICMP solo indica reachability del host. Para aplicacion web usa HTTP/HTTPS.

## Interpretar Dashboard y Analisis Operativo

Esta seccion explica como leer las vistas principales del panel cuando el sistema ya tiene checks, resultados e incidentes registrados.

### Como leer el Dashboard

El Dashboard muestra una lectura rapida del estado actual y de la tendencia reciente del monitoreo.

Bloques principales:

- `Monitors`: cantidad total de recursos cargados.
- `Monitor Checks`: cantidad total de pruebas configuradas.
- `Checks activos`: checks habilitados y listos para ejecucion manual o por scheduler.
- `Incidentes abiertos`: problemas actualmente activos.
- `Incidentes resueltos recientes`: incidentes cerrados dentro de la ventana reciente usada por el dashboard.

`Estado actual` resume el ultimo estado conocido de los checks.

- `up`: el ultimo resultado fue saludable.
- `degraded`: el check respondio, pero con una condicion de advertencia, por ejemplo latencia alta si aplica.
- `down`: el ultimo resultado indica falla o no disponibilidad.
- `unknown`: todavia no hay datos suficientes o no se ejecuto recientemente.

`Tendencia reciente` resume resultados recientes registrados en `check_results`. No es un SLA formal; es una lectura operativa basada en los resultados disponibles dentro del limite interno de consulta.

`Monitors por category` agrupa los monitores por clasificacion operativa, por ejemplo `web`, `api`, `database`, `network`, `server`, `printer` o `ap`. Sirve para entender rapidamente que tipo de activos predominan y donde se concentra el monitoreo.

`Checks con peor estado actual` muestra checks que actualmente estan en una condicion relevante, especialmente `down` o `degraded`. Si todos los checks estan `up`, la vista debe indicarlo en lugar de llenar una tabla sin problemas reales.

`Checks con mas fallas recientes` muestra checks con mayor cantidad de ejecuciones fallidas recientes. Es util para detectar checks ruidosos, inestables o mal configurados. Si no hay fallas recientes, la vista debe indicarlo explicitamente.

### Como leer Analisis operativo

Analisis operativo usa ventanas temporales simples, por ejemplo ultimas `24h` o ultimos `7d`, segun la opcion visible en la pantalla.

La ventana temporal define que resultados e incidentes se consideran para los rankings. Si cambias la ventana, pueden cambiar los checks mas inestables, los monitores con mas incidentes y los tiempos promedio.

`Checks mas inestables` muestra checks con mayor actividad problematica dentro de la ventana seleccionada. Normalmente combina cantidad de fallas recientes y cantidad de incidentes asociados.

`Monitores con mas incidentes` agrupa incidentes por monitor. Sirve para detectar recursos que generan problemas repetidos aunque cada problema haya sido causado por checks distintos.

`Tiempo medio de recuperacion` resume la duracion promedio de incidentes resueltos. Si no hay incidentes resueltos suficientes, el panel puede indicar que no hay base suficiente para calcularlo.

`Checks reincidentes` o `reincidencias recientes` identifica checks o monitores que tuvieron multiples incidentes dentro de la ventana. Esto ayuda a priorizar correccion de causas repetitivas, no solo fallas aisladas.

### Diferencia entre Fallas e Incidentes

`Fallas` son ejecuciones individuales registradas en `check_results`.

Ejemplos:

- una ejecucion HTTP devuelve timeout
- un ping ICMP no responde
- un TCP host:port no acepta conexion
- un DNS no resuelve el hostname

Cada ejecucion fallida puede sumar una falla.

`Incidentes` son la consolidacion operativa registrada en `incidents`.

NetPulse no abre incidente con una sola falla aislada. La logica operativa actual usa confirmacion por secuencia:

- apertura: `3` resultados consecutivos en estado problematico (`down` o `degraded`)
- cierre: `2` resultados consecutivos en estado `up`

Esto reduce ruido por microcortes o flapping, especialmente en servicios externos. Mientras el scheduler sigue ejecutando el check, puede haber varias fallas registradas antes de abrir un incidente, y tambien puede haber un primer `up` sin cerrar inmediatamente el incidente si todavia no se confirma la recuperacion.

Ejemplo simple:

- 10:00: el check falla por primera vez.
- 10:01: el check vuelve a fallar.
- 10:02: el check vuelve a fallar y recien ahi se abre un incidente.
- 10:03: el check vuelve a fallar y el incidente sigue abierto.
- 10:04: el check vuelve a `up`, pero el incidente sigue abierto.
- 10:05: el check vuelve a `up` y recien ahi el incidente se resuelve.

Resultado operativo:

- `Fallas`: 4
- `Incidentes`: 1

Por eso normalmente hay mas fallas que incidentes. Este comportamiento es correcto y deseable: evita abrir un incidente nuevo por cada microcorte, reduce ruido operativo y permite medir problemas reales con mejor estabilidad.

### Alertas e Incidentes

Las alertas operativas se envian solo cuando ocurre un evento de incidente:

- `incident_opened`
- `incident_resolved`

No se envia una alerta por cada ejecucion individual fallida. Si un check externo presenta fallas breves pero no alcanza el umbral de apertura, esas fallas quedan registradas en resultados, pero no generan incidente ni notificacion.

## Observaciones Importantes

No usar expected_status_code y allowed_status_codes al mismo tiempo.
Elegir uno solo para evitar comportamiento inconsistente.

Evitar monitorear puertos internos (ej: :8000) si el servicio se expone por proxy.
Monitorear siempre la URL publica.
