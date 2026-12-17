# Self-hosting

The container is self-contained and runs on any server with Docker. Minimal example with a reverse proxy:

```yaml
services:
  linkedin-analytics:
    image: ghcr.io/alialfredji/linkedin-analytics:latest
    env_file: .env
    volumes:
      - linkedin_data:/data

  caddy:
    image: caddy:2-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data

volumes:
  linkedin_data:
  caddy_data:
```

```
# Caddyfile
your-domain.com {
    reverse_proxy linkedin-analytics:8080
}
```

The image is private (`ghcr.io`). Authenticate with a GitHub PAT that has `read:packages` scope:

```bash
echo YOUR_GITHUB_PAT | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
```

## CI/CD

The GitHub Actions workflow at `.github/workflows/build-push.yml` builds and pushes the Docker image to `ghcr.io` on every push to `main`.

It logs in to `ghcr.io` with the built-in `GITHUB_TOKEN`, so no extra secret is needed.
