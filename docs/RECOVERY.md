# RECOVERY

## Objetivo

Permitir levantar NetPulse Core desde cero en un entorno nuevo usando los componentes reales del proyecto: Flask, PostgreSQL, migraciones Alembic, panel web y scheduler simple.

## 1. Clonar Proyecto

```bash
cd ~/codex-lab
git clone <repo-url> netpulse_core
cd netpulse_core
```

Si el codigo ya existe en el host:

```bash
cd ~/codex-lab/netpulse_core
```

## 2. Crear Entorno Virtual

```bash
python -m venv .venv
source .venv/bin/activate
```

## 3. Instalar Dependencias

```bash
pip install -r requirements.txt
```

## 4. Configurar `.env`

```bash
cp .env.example .env
```

Editar `.env`:

```bash
FLASK_ENV=development
SECRET_KEY=change-me
HOST=0.0.0.0
PORT=5000
DB_DRIVER=postgresql+psycopg
DB_HOST=localhost
DB_PORT=5432
DB_NAME=netpulse_core
DB_USER=netpulse
DB_PASSWORD=change-me
SCHEDULER_POLL_INTERVAL_SECONDS=5
LOG_LEVEL=INFO
LOG_FILE=logs/netpulse.log
LOG_MAX_BYTES=10485760
LOG_BACKUP_COUNT=5
LOG_RECENT_LINE_LIMIT=200
WEB_CONCURRENCY=2
GUNICORN_BIND=0.0.0.0:5000
GUNICORN_ACCESS_LOG=logs/gunicorn-access.log
GUNICORN_ERROR_LOG=logs/gunicorn-error.log
INCIDENT_OPEN_CONSECUTIVE_FAILURES=3
INCIDENT_RESOLVE_CONSECUTIVE_UPS=2
```

Tambien se puede usar `DATABASE_URL` si el entorno ya entrega una cadena PostgreSQL completa.

## 5. Levantar PostgreSQL

Ejemplo con PostgreSQL local ya instalado:

```bash
createdb netpulse_core
```

Si se requiere usuario dedicado:

```bash
createuser netpulse
psql -c "ALTER USER netpulse WITH PASSWORD 'change-me';"
psql -c "GRANT ALL PRIVILEGES ON DATABASE netpulse_core TO netpulse;"
```

En entornos donde PostgreSQL corre como servicio:

```bash
sudo systemctl start postgresql
```

En el laboratorio local de este proyecto tambien puede existir un datadir `.pgdata`, socket `.pgsocket` y log `.pglog`, pero esos archivos son del entorno local y no deben asumirse como mecanismo portable de despliegue.

## 6. Ejecutar Migraciones

```bash
source .venv/bin/activate
flask --app run db upgrade
```

Verificar revision actual:

```bash
flask --app run db current
```

La cadena incluye:

- `2765030f8d92_initial_schema.py`
- `8a6c4f1d2b10_stage4_manual_check_execution.py`
- `f3b2c4d5e6f7_stage5_incident_mvp.py`
- `a1b2c3d4e5f6_stage10_alerting_webhooks.py`
- `b7c8d9e0f1a2_stage11_telegram_notification_channel.py`
- `c2d3e4f5a6b7_stage13_discovery.py`
- `d4e5f6a7b8c9_stage13_guided_discovery_conversion.py`
- `e5f6a7b8c9d0_stage13_discovery_lifecycle.py`
- `f6a7b8c9d0e1_stage19_audit_logs.py`
- `a7b8c9d0e1f2_stage21_tcp_dns_check_types.py`
- `c9d0e1f2a3b4_stage23_app_settings.py`
- `d0e1f2a3b4c5_stage24_tls_check_type.py`
- `b8c9d0e1f2a3_stage22_monitor_category.py`

## 7. Crear Usuario Admin

```bash
source .venv/bin/activate
python scripts/ensure_web_admin.py
```

El script asegura de forma idempotente los roles base:

- `viewer`
- `operator`
- `admin`

Credenciales por defecto:

- email: `admin@example.local`
- password: `admin123`

Cambiar estas credenciales para cualquier entorno que no sea local.

## 8. Levantar Aplicacion Web

Para desarrollo local:

```bash
source .venv/bin/activate
python run.py
```

Para modo produccion simple con Gunicorn:

```bash
source .venv/bin/activate
FLASK_ENV=production scripts/start_web.sh
```

Abrir:

```text
http://localhost:5000
```

## 9. Ejecutar Scheduler

En otra terminal:

```bash
cd ~/codex-lab/netpulse_core
source .venv/bin/activate
python scripts/run_scheduler.py
```

Tambien puede ejecutarse con el script operativo:

```bash
source .venv/bin/activate
FLASK_ENV=production scripts/start_scheduler.sh
```

El scheduler usa `SCHEDULER_POLL_INTERVAL_SECONDS` y ejecuta `monitor_checks` habilitados cuyo intervalo ya vencio.

## 9.1. Runtime con systemd

El proyecto incluye plantillas de ejemplo:

- `deploy/systemd/netpulse-web.service`
- `deploy/systemd/netpulse-scheduler.service`

Ejemplo de instalacion en un host Linux si el codigo vive en `/opt/netpulse_core` y el usuario de servicio es `netpulse`:

```bash
sudo cp deploy/systemd/netpulse-web.service /etc/systemd/system/netpulse-web.service
sudo cp deploy/systemd/netpulse-scheduler.service /etc/systemd/system/netpulse-scheduler.service
sudo cp .env /etc/netpulse-core.env
sudo install -d -o netpulse -g netpulse /opt/netpulse_core/logs
sudo systemctl daemon-reload
sudo systemctl enable --now netpulse-web.service
sudo systemctl enable --now netpulse-scheduler.service
```

Comandos utiles:

```bash
sudo systemctl status netpulse-web.service
sudo systemctl status netpulse-scheduler.service
sudo systemctl restart netpulse-web.service
sudo systemctl restart netpulse-scheduler.service
journalctl -u netpulse-web.service -f
journalctl -u netpulse-scheduler.service -f
tail -f /opt/netpulse_core/logs/netpulse.log
tail -f /opt/netpulse_core/logs/gunicorn-error.log
```

Las unidades son plantillas. Ajustar `WorkingDirectory`, `ExecStart`, `User`, `Group` y `EnvironmentFile` segun el host real antes de usarlas.

Validacion de laboratorio:

- en laboratorio local WSL se instalaron units adaptadas en `/etc/systemd/system/`
- las plantillas genericas del repo en `deploy/systemd/` no se modificaron para ese entorno local
- se valido `netpulse-web.service` activo con la web corriendo bajo Gunicorn
- se valido `netpulse-scheduler.service` activo con el scheduler corriendo como proceso separado
- antes de habilitar systemd, detener procesos manuales como `python run.py`, `scripts/start_web.sh` o `python scripts/run_scheduler.py`
- dejar procesos manuales en paralelo con systemd puede provocar conflicto operativo; en la web el caso mas visible es competencia por puerto/runtime
- esta validacion confirma runtime persistente de laboratorio y no implica todavia paquete instalable final ni despliegue definitivo en servidor

## 9.2. Procedimiento de Actualizacion

```bash
cd /opt/netpulse_core
git pull
source .venv/bin/activate
pip install -r requirements.txt
flask --app run db upgrade
sudo systemctl restart netpulse-web.service
sudo systemctl restart netpulse-scheduler.service
sudo systemctl status netpulse-web.service
sudo systemctl status netpulse-scheduler.service
```

Aplicar migraciones antes de reiniciar evita errores por columnas o tablas faltantes cuando el codigo nuevo ya espera el esquema actualizado.

## 10. Validar Funcionamiento Basico

Validar salud:

```bash
curl http://localhost:5000/api/health
```

Validar panel:

1. entrar a `http://localhost:5000/login`
2. usar `admin@example.local` / `admin123`
3. confirmar que existen los `check_types` base, por ejemplo `http`, `icmp`, `tcp`, `dns` y `tls`
4. crear un `monitor` indicando tipo tecnico, categoria operativa y target
5. crear un `monitor_check`
6. ejecutar manualmente el check
7. revisar `Check Results`
8. forzar falla para abrir incidente
9. recuperar el target para resolver incidente

Nota operativa:

- la apertura y el cierre de incidentes ya no ocurren con un unico resultado aislado
- por defecto, NetPulse abre con `3` resultados consecutivos problematicos y resuelve con `2` resultados consecutivos `up`
- si pruebas manualmente un escenario de incidentes, debes ejecutar suficientes veces el check para alcanzar ambos umbrales

Validar discovery:

1. ir a `Discovery`
2. lanzar un job contra una IP controlada, por ejemplo `127.0.0.1`
3. revisar resultados
4. convertir un hallazgo con sugerencia
5. revisar `Monitors` y `Monitor Checks`
6. ejecutar el monitor_check creado

Validar alertas:

1. crear un `notification_channel` webhook, Telegram o email
2. crear `alert_rule` para `incident_opened`
3. crear `alert_rule` para `incident_resolved`
4. generar incidente y recuperacion
5. revisar receptor webhook, chat Telegram o mailbox SMTP

Validar hardening de secretos:

1. crear canal Telegram o email con token/password
2. editar el canal y confirmar que el secreto no se reimprime
3. guardar sin reingresar el secreto
4. generar una alerta para confirmar que el valor existente se conserva
5. revisar logs y confirmar que tokens/passwords no aparecen completos

Validar roles y usuarios:

1. entrar como admin
2. abrir `Usuarios`
3. crear un usuario `viewer`
4. crear un usuario `operator`
5. confirmar que `viewer` no ve botones de creacion/edicion/borrado
6. confirmar que `operator` no entra a `/logs`, `/users`, `/roles`, canales ni reglas
7. confirmar que admin mantiene acceso completo

Validar auditoria y eliminacion controlada:

1. crear un usuario de prueba sin actividad
2. confirmar que aparece boton `Eliminar`
3. eliminarlo y confirmar evento en `Auditoria`
4. crear o usar un usuario con monitor/canal/regla/discovery job asociado
5. confirmar que no aparece boton `Eliminar`
6. intentar borrado directo por URL/API y confirmar conflicto
7. desactivar el usuario con actividad en lugar de eliminarlo

Validar actividad y logs:

1. entrar al panel con un usuario autenticado
2. abrir `Actividad` y confirmar eventos recientes
3. entrar con usuario admin
4. abrir `Logs` y confirmar que aparecen lineas recientes
5. confirmar que un usuario no admin no puede acceder a `/logs`

## Problemas Frecuentes

### Enum PostgreSQL no acepta TELEGRAM

Sintoma:

```text
invalid input value for enum channel_type: "TELEGRAM"
```

Solucion:

```bash
flask --app run db upgrade
```

### Telegram responde 403

Si aparece:

```text
Forbidden: bots can't send messages to bots
```

El `chat_id` apunta a otro bot o a un destino invalido. Enviar `/start` al bot desde un usuario real y obtener `message.chat.id` via `getUpdates`.

### Webhook o Telegram sin red

Si aparece `Network is unreachable` o `Temporary failure in name resolution`, corregir DNS o salida HTTPS del servidor.

### ICMP queda en error

Si el sistema no tiene `ping`, instalarlo segun distribucion o usar checks HTTP.
