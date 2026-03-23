# stanley-ma

Music Assistant Server deployment files.

## Local directory layout

- `/home/guosq/musicassistant/data` -> container `/data` (MA config/database/logs)
- `/home/guosq/musicassistant/media` -> container `/media/local` (local music library)

## Start / upgrade

```bash
cd /home/guosq/.openclaw/workspace/stanley-ma
sudo docker compose pull
sudo docker compose up -d
```

## Check status

```bash
sudo docker compose ps
sudo docker logs --tail=100 music-assistant
```

## Access

- `http://127.0.0.1:8095`
- LAN: `http://<your-host-ip>:8095`
