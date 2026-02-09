# Finance App (Homelab Dev)

Guia rápido para subir o projeto em ambiente de desenvolvimento (homelab/Proxmox) com Docker Compose.

## Pré-requisitos
- Docker
- Docker Compose plugin (`docker compose`)

## Subida rápida (clone e roda)

```bash
git clone <URL_DO_REPO>
cd finance
cp .env.example .env
# ajuste senhas/chaves no .env

docker compose up --build -d
```

## Endpoints
- Frontend: `http://IP_DO_SERVIDOR:4200`
- Backend API: `http://IP_DO_SERVIDOR:8080/api`
- Postgres: `IP_DO_SERVIDOR:5432`

## Logs
```bash
docker compose logs -f postgres
docker compose logs -f backend
docker compose logs -f frontend
```

## Parar stack
```bash
docker compose down
```

## Reset completo (incluindo banco)
```bash
docker compose down -v
```

## Observações para homelab (dev)
- O frontend já faz proxy de `/api` para o backend internamente no container Nginx.
- Se acessar a UI por IP ou hostname diferente, ajuste `APP_CORS_ALLOWED_ORIGINS` no `.env`.
- Em produção real, prefira reverse proxy com HTTPS e não exponha o Postgres publicamente.
