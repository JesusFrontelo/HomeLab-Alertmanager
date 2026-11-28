# HomeLab Alertmanager <img src="docs/logos/png/gmail.png" alt="Gmail" width="80" align="right">

Alertmanager 0.27.0 para el procesamiento y envío de alertas de Prometheus.

## Arquitectura y relaciones

```mermaid
flowchart LR

    subgraph Fuentes de datos
        M1[<img src="docs/logos/png/ingeteam.png" width="40"><br>Inverter Ingeteam]
        H1[<img src="docs/logos/png/Linux.png" width="48"><br><b>Host Linux</b><br><small>CPU · disco · systemd</small>]
    end

    subgraph Recoleccion
        ME[<img src="docs/logos/png/Modbus.svg" width="80"><br>modbus_exporter]
        NE[<img src="docs/logos/prometheus.svg" width="48"><br><b>Node Exporter</b><br><small>localhost:9100</small>]
    end

    subgraph Observabilidad
        P[<img src="docs/logos/png/prometheus.png" width="40"><br>Prometheus]
        G[<img src="docs/logos/png/grafana.png" width="40"><br>Grafana]
        A[<img src="docs/logos/prometheus-dark.svg" width="48"><br><b>Alertmanager</b><br><small>localhost:9093</small>]
    end

    subgraph Notificaciones
        PF[<img src="docs/logos/png/Postfix.png" width="48"><br><b>Postfix relay</b><br><small>SMTP localhost:25</small>]
        GM[<img src="docs/logos/png/gmail.png" width="40"><br>Gmail SMTP relay]
        U[<img src="docs/logos/png/Mail_Receivers.png" width="48"><br><b>Destinatarios</b><br><small>Correo electrónico</small>]
    end

    M1 -->|Modbus 502| ME
    H1 -->|Metricas host| NE
    ME -->|/metrics| P
    NE -->|/metrics| P
    P -->|Consultas PromQL| G
    P -->|Alertas firing/resolved| A
    A -->|SMTP localhost:25| PF
    PF -->|SMTP TLS 587| GM
    GM --> U
```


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
