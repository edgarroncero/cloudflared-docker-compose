# cloudflared-docker-compose

A minimal Docker Compose setup for running a Cloudflare Tunnel using `cloudflared`.

## Files

- `docker-compose.yaml` – Docker Compose configuration
- `template.env` – Environment variable template for the tunnel token

## Prerequisites

- Docker
- Docker Compose
- A Cloudflare Tunnel token

## Usage

1. Copy the environment template:
   ```bash
   cp template.env .env
   ```

2. Edit `.env` and add your Cloudflare Tunnel token:
   ```env
   TUNNEL_TOKEN=your_token_here
   ```

3. Start the container:
   ```bash
   docker compose up -d
   ```

## Notes

- Uses the official `cloudflare/cloudflared` Docker image
- The container will automatically restart unless stopped
- Do not commit your `.env` file to version control

