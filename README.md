# Infraestrutura

Configuração de infraestrutura para ambiente de desenvolvimento local e produção.

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) (v20.10+)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2.0+)
- Git

## Estrutura de Repositórios

O projeto é composto por três repositórios que devem estar no mesmo diretório:

```
Exemplo/
├── projeto-unifil-infra/       # Este repositório (infraestrutura)
├── projeto-unifil-general-api/ # Backend Laravel
└── projeto-unifil-fe/          # Frontend React
```

## Setup do Ambiente de Desenvolvimento

### 1. Clonar os repositórios

```bash
git clone https://github.com/zyonzarhaf/projeto-unifil-infra.git
git clone https://github.com/zyonzarhaf/projeto-unifil-general-api.git
git clone https://github.com/zyonzarhaf/projeto-unifil-fe.git
```

### 2. Configurar variáveis de ambiente

```bash
cd projeto-unifil-infra
cp .env.example .env
```

Gere as chaves (só precisa de `openssl`, sem PHP):

```bash
echo "APP_KEY=base64:$(openssl rand -base64 32)"
echo "JWT_SECRET=$(openssl rand -hex 32)"
echo "REVERB_APP_KEY=$(openssl rand -hex 16)"
echo "REVERB_APP_SECRET=$(openssl rand -hex 16)"
```

Edite o arquivo `.env` e substitua `APP_KEY`, `JWT_SECRET`, `REVERB_APP_KEY` e `REVERB_APP_SECRET` pelos valores gerados.

O `.env` já traz `COMPOSE_FILE` apontando para `docker-compose.yml` e `docker-compose.dev.yml`, então todos os comandos `docker compose` abaixo usam o ambiente de desenvolvimento sem precisar de `-f`.

### 3. Subir os containers

```bash
docker compose up --build
```

### 4. Executar migrations e seeders

Em outro terminal:

```bash
# Aguardar o banco estar pronto
docker compose exec api php artisan migrate --force

# Popular dados iniciais (roles, permissions, usuário admin)
docker compose exec api php artisan db:seed
```

### 5. Acessar a aplicação

- **Frontend**: http://localhost:8080
- **API**: http://localhost:8080/api

Dados criados pelo seed (senha `12345678` para todos os usuários):

| E-mail | Papel |
|--------|-------|
| `superadmin@test.com` | Super-administrador (backoffice: organizações e usuários) |
| `admin@test.com` | Admin da "Nexa Software" |
| `camila.rodrigues@test.com` | Admin da "Atlas Logística" |
| `isabela.martins@test.com` | Admin da "Vértice Marketing" |

Cada organização tem 6 usuários (1 administrador e 5 membros), os cadastros base
(status, metodologias com etapas e papéis) e 3 projetos com tarefas, comentários e
horas apontadas.

## Comandos Úteis

### Logs

```bash
# Todos os serviços
docker compose logs -f

# Serviço específico
docker compose logs -f api
docker compose logs -f frontend
docker compose logs -f caddy
```

### Executar comandos no backend

```bash
# Artisan
docker compose exec api php artisan <comando>

# Composer
docker compose exec api composer <comando>

```

### Testes do backend

A imagem da API não tem as dependências de teste, e os testes **apagam o banco** que usam (`RefreshDatabase`). Rode-os num banco separado, com uma cópia do código dentro de um container descartável:

```bash
# Uma vez: cria o banco de testes
docker compose exec db createdb -U laravel projeto_unifil_testes

docker compose run --rm --no-deps \
  -v "$(pwd)/../projeto-unifil-general-api:/src:ro" \
  -e DB_DATABASE=projeto_unifil_testes \
  api sh -c "cp -a /src/. /app && touch .env && composer install -q && php artisan test"
```

Nunca rode `php artisan test` contra o banco `projeto_unifil`.

### Executar comandos no frontend

```bash
docker compose exec frontend npm run <comando>
```

### Reiniciar serviços

```bash
docker compose restart api
docker compose restart frontend
```

### Parar e remover containers

```bash
# Parar
docker compose down

# Parar e remover volumes (apaga dados do banco)
docker compose down -v
```

### Rebuild de um serviço específico

```bash
docker compose up --build api
docker compose up --build frontend
```

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                      localhost:8080                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Caddy (Reverse Proxy)                   │
│                                                             │
│   /api/*  ──────────────────────▶  api:8000 (Laravel)       │
│   /app/*  ──────────────────────▶  reverb:8080 (WebSocket)  │
│   /*      ──────────────────────▶  frontend:5173 (Vite)     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   PostgreSQL (db:5432)                      │
│                                                             │
│   Porta externa: localhost:5433                             │
└─────────────────────────────────────────────────────────────┘
```

## Serviços

| Serviço | Descrição | Porta Interna | Porta Externa |
|---------|-----------|---------------|---------------|
| caddy | Reverse proxy | 80 | 8080 |
| api | Backend Laravel (PHP 8.4) | 8000 | - |
| reverb | WebSocket (Laravel Reverb), tempo real do canvas | 8080 | - |
| frontend | Frontend React (Vite) | 5173 | - |
| db | PostgreSQL 16 | 5432 | 5433 |

## Conectar ao Banco de Dados

```bash
# Via psql
psql -h localhost -p 5433 -U laravel -d projeto_unifil

# Via Docker
docker compose exec db psql -U laravel -d projeto_unifil
```

## Troubleshooting

### Erro de permissão no frontend (node_modules)

O `node_modules` fica num volume anônimo do container `frontend`; recrie o container junto com ele:

```bash
docker compose rm -sfv frontend
docker compose up --build -d frontend
```

### Banco de dados não conecta

Verifique se o container do banco está rodando:

```bash
docker compose ps db
docker compose logs db
```

### Migrations falham

Aguarde o banco estar completamente inicializado:

```bash
docker compose exec db pg_isready -U laravel
# Quando retornar "accepting connections", execute as migrations
```

### Limpar tudo e recomeçar

```bash
docker compose down -v
docker system prune -f
docker compose up --build
```

## Documentação Adicional

- [Arquitetura do Sistema](docs/arquitetura.md)
- [Autenticação](docs/autenticacao.md)
- [Modelo de Domínio](docs/dominio.md)

## Produção

O deploy em produção é automatizado via GitHub Actions. Consulte os workflows em `.github/workflows/` para detalhes.

O tempo real (Reverb) exige três secrets no repositório, além dos já existentes: `REVERB_APP_ID`, `REVERB_APP_KEY` e `REVERB_APP_SECRET` (gere com `openssl rand -hex 16`). A mesma `REVERB_APP_KEY` é pública e vai no build do frontend.
