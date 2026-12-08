# How to Run Classic Freenet with Docker Compose

This guide runs the Java Freenet node from this repository's Docker image. It
is not the Rust-based Freenet Core image. The image's bundled Nginx is
published directly on host port 8888 and proxies to Java FProxy.

## Prerequisites

- Docker Engine with Docker Compose v2 on a Linux host.
- `host01.local` resolves to the Docker host.

The compose file preserves node state in `./conf`, `./data`, and `./download`.
Do not delete these directories when updating the image.

## Start the node

From the repository root:

```sh
docker compose pull
docker compose up -d
docker compose ps
```

Open <http://host01.local:8888>. The bundled Nginx restricts access to
private-network source addresses and does not require a login. HTTP is
unencrypted; use a trusted network and restrict TCP 8888 with the host
firewall.

## Network layout

- Docker publishes the Freenet image's bundled Nginx on host TCP 8888 to
  container TCP 80. It proxies to Java FProxy on container port 8888.
- The Freenet API/FCP port 9481 is available only on host loopback.
- Freenet peers use UDP ports 12345 (darknet) and 12346 (opennet). Allow these
  through the host firewall and forward them through the router if inbound
  peer connections are needed.
- Nginx is part of the Freenet container; no separate Nginx service or host
  networking is used.
- Nginx has no TLS or Basic Authentication. Any client in an allowed private
  source range can access FProxy. Do not expose TCP 8888 to the public Internet.

## Verify and troubleshoot

```sh
docker compose ps
docker compose logs --tail=100 freenet
curl -fsS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:8888/wizard/
```

- **Nginx returns 502:** check that the Freenet container is running and Java
  FProxy on port 8888 has started.
- **FProxy rejects the request:** keep the original `Host` header in
  the bundled Nginx configuration and ensure `/conf/freenet.ini` allows
  loopback clients. Nginx proxies to FProxy from `127.0.0.1`.
- **No peer connections:** check host/router rules for UDP 12345 and 12346.
  Docker bridge NAT can reduce direct peer connectivity.
