# How to Run Classic Freenet with Docker Compose

This guide runs the Java Freenet node from this repository's Docker image. It
is not the Rust-based Freenet Core image. Nginx is the network-facing FProxy
endpoint on port 8888; the node's own Nginx serves the internal FProxy on port
80.

## Prerequisites

- Docker Engine with Docker Compose v2 on a Linux host.
- `host01.local` resolves to the Docker host. For another hostname, update
  `server_name` in `nginx/default.conf`.

The compose file preserves node state in `./conf`, `./data`, and `./download`.
Do not delete these directories when updating the image.

## Start the node

From the repository root:

```sh
docker compose pull
docker compose up -d
docker compose ps
```

Open <http://host01.local:8888>. Nginx restricts access to private-network
source addresses and does not require a login. HTTP is unencrypted; use a
trusted network and restrict TCP 8888 with the host firewall.

## Network layout

- Nginx publishes TCP 8888 and proxies to the Freenet image's internal HTTP
  listener on port 80. That internal listener proxies to Java FProxy on port
  8888.
- The Freenet API/FCP port 9481 is available only on host loopback.
- Freenet peers use UDP ports 12345 (darknet) and 12346 (opennet). Allow these
  through the host firewall and forward them through the router if inbound
  peer connections are needed.
- Nginx and Freenet share an internal Compose network. Freenet also joins a
  bridge network for peer traffic; host networking is not used.
- Nginx has no TLS or Basic Authentication. Any client in an allowed private
  source range can access FProxy. Do not expose TCP 8888 to the public Internet.

## Verify and troubleshoot

```sh
docker compose ps
docker compose logs --tail=100 freenet nginx
curl -I http://127.0.0.1:8888/
```

- **Nginx returns 502:** check that the Freenet container is running and its
  internal listener on port 80 has started.
- **FProxy rejects the request:** keep the original `Host` header in
  `nginx/default.conf` and ensure `/conf/freenet.ini` allows loopback clients.
  The container's internal Nginx proxies to FProxy from `127.0.0.1`.
- **No peer connections:** check host/router rules for UDP 12345 and 12346.
  Docker bridge NAT can reduce direct peer connectivity.
