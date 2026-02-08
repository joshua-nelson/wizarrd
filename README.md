# Wizarr

Wizarr is an automatic user invitation system for Plex, Jellyfin, Emby, and AudiobookShelf. Create a unique link, share it with a user, and they will automatically be invited to your media server. Users are guided through downloading the client and configuring request software.

## Features

- Automatic invitation to your media server (Plex, Jellyfin, Emby, AudiobookShelf)
- Secured invitation environment
- Plug-and-play SSO support
- Multi-tiered invitations
- Duration-based membership
- Guides users to download the media client
- Requests integration (Overseerr, Ombi)
- Discord server integration
- Customizable wizard steps with Markdown support
- Multi-language support (25+ languages)
- Passkey (WebAuthn) authentication
- REST API with OpenAPI/Swagger documentation

## Installation

### Prerequisites

- Docker and Docker Compose (recommended), **or**
- Python 3.13+ and [uv](https://docs.astral.sh/uv/) for manual installation

### Quick Start with Docker Compose (Recommended)

1. Create a `docker-compose.yml` file:

```yaml
services:
  wizarr:
    container_name: wizarr
    image: ghcr.io/wizarrrr/wizarr
    ports:
      - 5690:5690
    volumes:
      - /path/to/appdata:/data
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
```

2. Start the container:

```bash
docker compose up -d
```

3. Open your browser and navigate to `http://localhost:5690` to complete the setup wizard.

> **Important:** Replace `/path/to/appdata` with a valid directory on your host. This volume persists your Wizarr database and settings across container restarts and updates.

> **Tip:** Set the `TZ` variable to your [TZ database timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

### Docker CLI

```bash
docker run -d \
  --name wizarr \
  -p 5690:5690 \
  -v /path/to/appdata:/data \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Europe/London \
  --restart unless-stopped \
  ghcr.io/wizarrrr/wizarr
```

### Unraid

1. Ensure you have the **Community Applications** plugin installed.
2. In the Community Applications app store, search for **Wizarr**.
3. Click **Install**.
4. Adjust the **Host Port** and **Host Path 1** (Appdata) as needed, along with the environment variables.
5. Click **Apply** and access Wizarr at `http://<ServerIP>:<HostPort>`.

## Environment Variables

| Variable | Description | Default |
|---|---|---|
| `PUID` | User ID for file permissions | `1000` |
| `PGID` | Group ID for file permissions | `1000` |
| `TZ` | Container timezone ([TZ database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)) | `UTC` |
| `DISABLE_BUILTIN_AUTH` | Set to `true` only when using an external auth provider (Authelia, Authentik, etc.) | `false` |
| `FORCE_LANGUAGE` | Override automatic language detection with a specific locale | — |
| `GUNICORN_WORKERS` | Number of Gunicorn worker processes | `4` |
| `GUNICORN_TIMEOUT` | Worker timeout in seconds | `120` |
| `GUNICORN_LOG_LEVEL` | Gunicorn log verbosity (`debug`, `info`, `warning`, `error`) | `warning` |

## Data Persistence

All persistent data is stored in the `/data` volume inside the container:

| Path | Contents |
|---|---|
| `/data/database/database.db` | SQLite database (invitations, users, servers, settings) |
| `/data/database/secrets.json` | Application secret key |
| `/data/database/sessions/` | User session files |

Back up the `/data` directory to preserve your configuration.

## Updating

### Docker Compose

```bash
docker compose pull wizarr
docker compose up -d
```

### Docker CLI

```bash
docker stop wizarr && docker rm wizarr
docker pull ghcr.io/wizarrrr/wizarr
docker run -d \
  --name wizarr \
  -p 5690:5690 \
  -v /path/to/appdata:/data \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Europe/London \
  --restart unless-stopped \
  ghcr.io/wizarrrr/wizarr
```

## Reverse Proxy

If you are exposing Wizarr externally, a reverse proxy with SSL is recommended. Configuration examples for Nginx, Traefik, and Caddy are available in the [Reverse Proxy documentation](docs/getting-started/reverse-proxy.md).

## Development Setup

### Prerequisites

- [uv](https://docs.astral.sh/uv/) (Python package manager)
- Node.js / npm ([nvm](https://github.com/nvm-sh/nvm) recommended)

### Getting Started

```bash
git clone https://github.com/wizarrrr/wizarr.git
cd wizarr
uv run dev.py
```

Wizarr is now accessible at `http://127.0.0.1:5000`.

### Running Tests

```bash
uv sync --locked
uv run pytest
```

### API Documentation

When running, the interactive API documentation is available at `/api/docs/`.

## Further Documentation

- [Installation Details](docs/getting-started/installation.md)
- [Reverse Proxy Setup](docs/getting-started/reverse-proxy.md)
- [SSO Configuration](docs/using-wizarr/single-sign-on-sso.md)
- [Discord Integration](docs/using-wizarr/discord-integration.md)
- [Customize the Wizard](docs/using-wizarr/customise-steps.md)
- [Obtain a Plex Token](docs/plex/obtain-a-plex-token.md)
- [REST API](docs/API.md)
- [Contributing](docs/contribute/development.md)
- [Translations](docs/contribute/translate.md)

## License

See [LICENSE.md](LICENSE.md) for details.
