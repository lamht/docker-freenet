# Docker Freenet

This repository runs the classic Java Freenet node (Hyphanet/Fred), not
Freenet Core. The image's bundled Nginx serves FProxy directly through Docker
port 8888.

## Start

Run from the repository root:

```sh
docker compose pull
docker compose up -d
docker compose ps
```

Open <http://host01.local:8888>. The bundled Nginx allows private-network
source addresses without a login. HTTP is unencrypted; restrict port 8888 to a
trusted LAN and firewall it from public access.

The FCP interface is available only on host loopback at port 9481. Peer
traffic uses UDP ports 12345 and 12346. See the
[startup guide](docs/guides/freenet-java-network-access.md) for network and
storage details.
