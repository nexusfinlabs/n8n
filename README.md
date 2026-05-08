# n8n — self-hosted en openclawd-vps

Despliegue de [n8n](https://n8n.io) self-hosted en `openclawd-vps`, accesible en
`https://n8n.nexusfinlabs.com` a traves de Caddy (reverse proxy maestro del VPS).

| Pieza | Valor |
|---|---|
| Dominio | `n8n.nexusfinlabs.com` |
| Host | openclawd-vps (`87.106.255.73`) |
| Puerto interno | `127.0.0.1:5009` (mapeado al `5678` del contenedor) |
| Imagen | `docker.n8n.io/n8nio/n8n:latest` |
| Persistencia | volumen Docker `n8n_data` (DB SQLite + binarios) |
| TLS | gestionado por Caddy (Let's Encrypt) |
| Auth | sistema de usuarios nativo de n8n (owner se crea en primer login) |
| Systemd unit | `n8n.service` |

## Setup inicial en el VPS (una sola vez)

```bash
ssh openclawd-vps

# 1. Clonar el repo
sudo mkdir -p /opt/n8n
sudo chown $USER:$USER /opt/n8n
git clone git@github.com:nexusfinlabs/n8n.git /opt/n8n
cd /opt/n8n

# 2. Generar el .env con la clave de encriptado
cp .env.example .env
ENC_KEY="$(openssl rand -hex 32)"
sed -i "s|^N8N_ENCRYPTION_KEY=.*|N8N_ENCRYPTION_KEY=${ENC_KEY}|" .env
chmod 600 .env

# 3. Guardar la clave fuera del VPS (gestor de secretos)
echo "GUARDA esta clave en sitio seguro: ${ENC_KEY}"

# 4. Levantar el stack para verificar
docker compose pull
docker compose up -d
docker compose logs -f n8n   # Ctrl+C cuando veas "Editor is now accessible..."

# 5. Instalar systemd unit (auto-arranque tras reboot)
sudo cp systemd/n8n.service /etc/systemd/system/n8n.service
sudo systemctl daemon-reload
sudo systemctl enable --now n8n.service
sudo systemctl status n8n.service
```

Tras el primer arranque, abre `https://n8n.nexusfinlabs.com` y crea la cuenta
de owner. n8n NO permite acceso anonimo: el primer login fuerza la creacion de
ese usuario y a partir de ahi el resto se gestiona desde Settings -> Users.

## Operativa diaria

```bash
# Estado
sudo systemctl status n8n.service
docker compose -f /opt/n8n/docker-compose.yml ps

# Logs
docker compose -f /opt/n8n/docker-compose.yml logs -f --tail=200 n8n

# Reinicio
sudo systemctl restart n8n.service

# Actualizar a la ultima version (latest tag)
cd /opt/n8n
git pull
docker compose pull
docker compose up -d
```

## Backups

Los datos viven en el volumen Docker `n8n_data` (workflows, credenciales,
ejecuciones, SQLite). Backup recomendado nocturno:

```bash
# Snapshot del volumen
docker run --rm \
  -v n8n_n8n_data:/data:ro \
  -v /opt/n8n/backups:/backup \
  alpine tar czf /backup/n8n-$(date +%F).tgz -C /data .
```

> El `.env` contiene `N8N_ENCRYPTION_KEY`. Sin esa clave, el backup del volumen
> es inutilizable. Hacer copia de ambos.

## Webhooks

Tanto la URL de webhook (production) como el editor estan en
`https://n8n.nexusfinlabs.com`. Los nodos Webhook generan URLs del tipo
`https://n8n.nexusfinlabs.com/webhook/<path>` y `/webhook-test/<path>`. Caddy
reenvia todo el dominio al contenedor sin filtros, por lo que los webhooks
funcionan sin configuracion adicional.

## Ficheros del repo

| Ruta | Funcion |
|---|---|
| `docker-compose.yml` | Definicion del servicio n8n + volumen + healthcheck. |
| `.env.example` | Plantilla de variables de entorno (copiar a `.env`). |
| `systemd/n8n.service` | Unit de systemd para auto-arranque y control. |

## Relacion con otros repos

- `nexusfinlabs/Caddyfile-vps` — bloque `n8n.nexusfinlabs.com` que hace
  `reverse_proxy 127.0.0.1:5009`.
- Inventario en `Caddyfile-vps/INFRA.md`.
