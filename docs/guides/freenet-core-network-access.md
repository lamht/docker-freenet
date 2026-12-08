# How to Start Freenet Core with Docker Compose

This guide starts the Rust-based Freenet Core node with Nginx access from a
private network. Nginx serves HTTP on port 8888 without a login; access is
restricted by source IP to private-network ranges. Freenet's API is not
published to a host port.

## Prerequisites

- Docker Engine with Docker Compose v2 on a Linux host.
- The hostname `host01.local` resolves to the Docker host. If you use another
  hostname, update `server_name` in `nginx/default.conf` and
  `FREENET_ALLOWED_HOST` in `docker-compose.yml`. The allowed host must include
  the external port, for example `host01.local:8888`.

Run the commands below from the repository root.

## Start the services

```sh
docker compose config --quiet
docker compose up -d
docker compose ps
```

Open <http://host01.local:8888>. No Nginx login is required.

To follow startup and connection logs:

```sh
docker compose logs -f freenet nginx
```

## Network layout

- Nginx publishes TCP port 8888 and proxies to the Core API on port 8889.
- The API port is not published to the host. Nginx and Core share the private
  `freenet-api` Compose network.
- Core publishes UDP port 31337 for peer transport. Allow that port through the
  host firewall and forward it through the router if inbound peer connections
  are needed.
- The Nginx configuration allows private-network source addresses but has no
  authentication. Any device in an allowed network can access this privileged
  API, so restrict TCP 8888 further with the host firewall and do not expose it
  to the public Internet. HTTP is unencrypted; use only on a trusted network.

The node uses bridge networking rather than host networking. Docker NAT can
reduce UDP hole-punching reliability; publishing UDP 31337 does not guarantee
that every peer can connect directly.

## Verify and troubleshoot

Check Core's container health:

```sh
docker inspect --format '{{.State.Health.Status}}' freenet
```

Common symptoms:

- **HTTP 401 or 403:** Nginx Basic Authentication is disabled. Check the Core
  and Nginx logs to determine whether the response comes from the Core API or
  from another access rule.
- **“Host header not allowed”:** ensure `FREENET_ALLOWED_HOST` exactly matches
  the browser's host and port, and keep `proxy_set_header Host $http_host` in
  `nginx/default.conf`.
- **“Origin not trusted” in WebSocket logs:** the proxy must preserve the
  browser's `Host` header including `:8888`; do not replace `$http_host` with
  `$host`.
- **No peer connections:** check outbound UDP and host/router rules for UDP
  31337. Bridge NAT can still prevent direct inbound peer connections.
