# HomeLab Alertmanager <img src="docs/logos/png/gmail.png" alt="Gmail" width="80" align="right">

Alertmanager 0.27.0 para el procesamiento y envío de alertas de Prometheus.

## Arquitectura y relaciones

```mermaid
flowchart LR
	subgraph Sources[Fuentes de datos]
		INV[Inversor Ingeteam]
		HOST[Host Linux]
	end
	subgraph Collection[Recolección]
		MODBUS[modbus_exporter :9602]
		NODE[node_exporter :9100]
	end
	subgraph Monitoring[Observabilidad]
		PROM[Prometheus]
		GRAF[Grafana]
		ALERT[Alertmanager]
	end
	subgraph Notifications[Notificaciones]
		POSTFIX[Postfix relay :25]
		GMAIL[Gmail SMTP TLS :587]
	end
	INV -->|Modbus TCP 502| MODBUS
	HOST -->|Métricas del host| NODE
	MODBUS -->|/modbus| PROM
	NODE -->|/metrics| PROM
	PROM -->|PromQL| GRAF
	PROM -->|Alertas firing/resolved| ALERT
	ALERT -->|SMTP localhost:25| POSTFIX
	POSTFIX -->|SMTP TLS 587| GMAIL
```

![Diagrama de arquitectura y relaciones del HomeLab](docs/architecture.svg)

## Contenido

- `alertmanager.yml`: rutas, receptores y configuración SMTP.
- `templates/email.tmpl`: plantilla de correo.
- `systemd/alertmanager.service`: unidad systemd.

## Instalación

```text
/opt/alertmanager/alertmanager
/opt/alertmanager/alertmanager.yml
/opt/alertmanager/templates
/opt/alertmanager/data
```

## Servicio

```bash
sudo cp systemd/alertmanager.service /etc/systemd/system/alertmanager.service
sudo systemctl daemon-reload
sudo systemctl enable --now alertmanager
sudo systemctl status alertmanager --no-pager
```

El servicio usa `/opt/alertmanager/alertmanager.yml` y admite secretos externos en:

```text
/etc/default/alertmanager-secrets
```

## SMTP

La configuración puede utilizar un relay SMTP local en `127.0.0.1:25`, con Postfix como relay de Gmail. Instalar y configurar Postfix por separado antes de habilitar envío real.

## Recarga

```bash
curl -X POST http://127.0.0.1:9093/-/reload
curl http://127.0.0.1:9093/-/healthy
```

## Seguridad

No incluir contraseñas de Gmail, app passwords, SMTP credentials ni secretos dentro de `alertmanager.yml`.
