# testweb

A minimal frontend prepared for reproducible Alloy development sessions.

## Run with Docker Compose

```sh
docker compose -f docker-compose.alloy.yaml up -d
```

The site listens on `http://localhost:3000`, and its health endpoint is available at `http://localhost:3000/health`. Alloy proxies the site through `http://localhost:8080`.
