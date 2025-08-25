# Minecraft-Server-Proxy

A NGINX Reverse Proxy for Minecraft servers

> Currently only testen for Minecraft Java servers.

## Setup

### Config

- Edit [`NGINX/stream.d/mc.conf`](NGINX/stream.d/mc.conf).
  - Replace `your.mc.server.ip:25565` on `line 2` with your actual mc server IP and Port.

### Run

- Install [Docker](https://docs.docker.com/engine/install/) (or [Docker Desktop](https://www.docker.com/products/docker-desktop/) for windows).
- Run `docker compose up` to start the container.

### Changing Proxy port (optional, default is fine)

- Edit [`NGINX/stream.d/mc.conf`](NGINX/stream.d/mc.conf)
  - Edit the `listen` port on `line 6` to match your desired port.
- Edit [`docker-compose.yml`](docker-compose.yml).
  - Replace `"25565:25565"` on `line 5` with your new port you assigned: `"[new port]:[new port]"`.

> Changing the port will require clients to supply a port number with their Server Address
