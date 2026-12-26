# setup bridge network "proxy"
- shared network for Caddy reverse proxy
```bash
docker network create proxy
```
## run
```bash
docker compose up -d
```

# setup Caddy reverse proxy
## docker-compose.yaml
```yaml
services:
  caddy:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    networks:
      - proxy

volumes:
  caddy_data:
  caddy_config:

networks:
  proxy:
    external: true    # síť existuje mimo tento projekt, Compose ji nevytváří ani nemaže

```
## Caddyfile 
```Caddyfile
sync.example.com {
	reverse_proxy couchdb:5984
}
```

# web UI admin
- use credentials from .env
```
https://sync.example.com/_utils/
```