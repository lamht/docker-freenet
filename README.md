# Docker Freenet

This repository provides an unofficial Docker Compose setup for Freenet. The
current Compose configuration runs Rust-based Freenet Core behind Nginx.

## Start the current Compose deployment

No certificate or password file is needed. Run these commands from the
repository root:

```sh
docker compose config --quiet
docker compose up -d
docker compose ps
```

Open <http://host01.local:8888>. Nginx does not require a login; access is
limited to private-network source addresses. Traffic is unencrypted, so use
this only on a trusted network and restrict TCP 8888 with the host firewall.
See the [startup guide](docs/guides/freenet-core-network-access.md) for details.

## Legacy Java image

The old `5nafu/freenet` Java image instructions are no longer applicable to the
current Compose configuration. The Java image used FProxy on port 8888 and
configured peer UDP ports through `darknetport` and `opennetport`; those
settings do not apply to Freenet Core.
