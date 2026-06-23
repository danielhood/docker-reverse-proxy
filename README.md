# Traefik reverse proxy (LAN, HTTP only)

Traefik listens on **port 80** on the host (`deck-build.lan`) and routes requests to backend containers by hostname (or path). All traffic is plain HTTP — suitable for a local LAN where TLS is not required.

```
Client --HTTP:80--> deck-build.lan (Traefik) --HTTP--> my-app:8080
                                              --HTTP--> other-app:80
```

## Setup

1. Ensure `deck-build.lan` resolves on your LAN to the Docker host (DNS or `/etc/hosts`).
2. Start Traefik:

```bash
cd docker-reverse-proxy
docker compose up -d
```

3. In each app's **separate** compose file, join the `proxy` network and add Traefik labels (see commented examples at the bottom of `docker-compose.yml`).

4. Start your app stacks:

```bash
cd ../my-app
docker compose up -d
```

5. Test:

```bash
curl http://my-app.deck-build.lan
```

## Routing rules

Traefik matches the HTTP **Host** header. Each service typically gets its own subdomain:

| URL | Routes to |
|-----|-----------|
| `http://my-app.deck-build.lan` | container with matching `Host(...)` label |
| `http://deck-build.lan/api` | container with `PathPrefix(`/api`)` rule |

The `loadbalancer.server.port` label must match the port your app listens on **inside** the container.

## Traefik dashboard (optional)

```bash
cp traefik/dynamic/dashboard.yml.example traefik/dynamic/dashboard.yml
```

Add DNS for `traefik.deck-build.lan`, then open `http://traefik.deck-build.lan`.

## Network

This compose file creates a Docker network named `proxy`. Other compose files reference it as:

```yaml
networks:
  proxy:
    external: true
```

Only Traefik publishes port 80 to the host; backend containers stay on the internal network.

## Troubleshooting

### `client version 1.24 is too old` in Traefik logs

Docker Engine 28+ raised the minimum API version (1.40+; Docker 29 requires 1.44). Traefik **v3.3 and older** hard-code API 1.24, so the Docker provider never discovers backends and all routes return **404**.

**Fix:** use Traefik **v3.6.6+** (this repo pins `traefik:v3.6.6`), then recreate:

```bash
docker compose pull
docker compose up -d --force-recreate
```

Verify the provider connects (no repeating docker API errors in `docker logs traefik`).
