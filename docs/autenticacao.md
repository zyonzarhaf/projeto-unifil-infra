# Autenticação e Controle de Acesso

## Autenticação via JWT

O sistema utiliza **JSON Web Tokens (JWT)** para autenticação stateless.

### Fluxo de Login

```
1. POST /api/login (email + password)
2. Valida credenciais
3. Gera JWT com claims do usuário
4. Token dividido em dois cookies:
   ├── token_payload (cookie normal, JS pode ler)
   └── token_signature (cookie HttpOnly, protegido)
5. Frontend lê claims do token_payload (via jose)
6. Middleware JwtFromCookie reconstrói o Bearer token nos requests
```

### Claims do JWT

| Claim | Descrição |
|-------|-----------|
| `sub` | ID do usuário |
| `usuario_nome` | Nome do usuário |
| `usuario_sobrenome` | Sobrenome do usuário |
| `usuario_usuario` | Username |
| `usuario_email` | Email |
| `usuario_papel` | Papel na organização da sessão (`super-administrador` no backoffice) |
| `organizacao_id` | ID da organização selecionada |
| `organizacao_nome` | Nome da organização |
| `projeto_id` | ID do projeto selecionado |
| `projeto_titulo` | Título do projeto |
| `permissions` | Permissões (comprimidas com DEFLATE) |
| `csrf_token` | Token CSRF embutido |

### Compressão de Permissões

O claim `permissions` é comprimido com DEFLATE e codificado em base64url para reduzir o tamanho do token. O frontend descomprime usando `pako.inflateRaw`.

### Proteção CSRF

O JWT inclui um `csrf_token`. O frontend extrai esse token do cookie `token_payload` e envia no header `X-XSRF-TOKEN`. Requests mutáveis (POST, PUT, DELETE) são validados pelo middleware `VerifyJwtCsrfToken`.

---

## Controle de Acesso (RBAC)

Implementado com **Spatie Laravel Permission** com suporte a Teams.

### Roles

| Papel | Escopo | Permissões |
|------|--------|------------|
| `super-administrador` | Backoffice (team `0`, sem organização na sessão) | Organizações e usuários de todas as organizações; não acessa dados das organizações |
| `administrador` | Organização | CRUD completo no contexto; cria membros e administradores, altera e exclui só membros |
| `membro` | Organização | CRUD de projetos, tarefas, etapas, status, papéis e comentários; só lê metodologias |

### Permissões

Usam padrão wildcard em português: `projetos.*`, `tarefas.listar`, `usuarios.criar`, etc. (`listar`, `visualizar`, `criar`, `atualizar`, `excluir`).

Permissões especiais: `usuarios.*-entre-organizacoes` (usuários de qualquer organização) e `backoffice.acessar` (identifica o super-administrador para o front).

---

## Multi-tenancy por Organização

### Contexto de Organização

O JWT carrega o `organizacao_id` do contexto atual.

### Troca de Contexto

```
GET  /api/sessao/organizacao (ou /projeto)
└── Organizações do usuário (+ projetos da organização da sessão)

POST /api/sessao/organizacao (ou /projeto)  { organizacao_id?, projeto_id? }
├── Valida acesso à organização e ao projeto
├── Invalida token atual
└── Gera novo JWT com novo contexto (projeto omitido = sem projeto)
```

O super-administrador não seleciona organização nem projeto (403).

### Filtragem Automática

`OrganizacaoScope` adiciona `WHERE organizacao_id = X` em todas as queries de models que estendem `OrganizacaoModel`.

---

## Níveis de Acesso por Rota

| Nível | Middlewares | Exemplos |
|-------|-------------|----------|
| Público | - | `/login`, `/forgot-password` |
| Autenticado | `auth:api` | `/logout`, `/sessao/*`, `/usuarios`, `/organizacoes` |
| + Organização | `require.organizacao` | `/projetos`, `/metodologias`, `/etapas` |
| + Projeto | `require.projeto` | `/tarefas`, `/comentarios`, `/status`, `/papeis`, `/canvas`, `/broadcasting/auth` |

Qualquer usuário vê e edita os próprios dados em `GET|PUT /api/usuarios/{id}` (sem alterar papel ou organizações).

---

## Middlewares

| Middleware | Função |
|------------|--------|
| `JwtFromCookie` | Reconstrói Bearer token a partir dos cookies |
| `VerifyJwtCsrfToken` | Valida CSRF token em requests mutáveis |
| `ResolveOrganizacaoContext` | Lê org do JWT e registra no container |
| `RequireOrganizacaoContext` | Bloqueia acesso sem org selecionada |
| `ResolveProjetoContext` | Lê projeto do JWT e registra no container |
| `RequireProjetoContext` | Bloqueia acesso sem projeto selecionado |
