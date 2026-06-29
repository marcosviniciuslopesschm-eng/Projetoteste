# ProjetoWeb3 — Nexus Games 🎮

Backend (Node/Express/Prisma/Postgres) + Frontend (Next.js) já linkados.

```
ProjetoWeb3/
├── backend/    # API Express + Prisma (porta 3333)
└── frontend/   # Next.js (porta 3000) — fala com a API via /api/*
```

## 1) Backend

Pré-requisito: PostgreSQL rodando e o banco da `DATABASE_URL` criado
(`.env` → `PedidosETEC`). Ajuste usuário/senha/porta se precisar.

```bash
cd backend
yarn install            # instala dependências
npx prisma generate     # gera o client do Prisma
yarn prisma migrate dev # cria as tabelas
yarn dev                # sobe em http://localhost:3333  (Server ON!)
```

Rotas disponíveis:
- `POST /novousuario` → cadastro (nome, email, senha)
- `POST /session`     → login (email, senha) → retorna `{ id, nome, email, token }`

## 2) Frontend (em outro terminal)

```bash
cd frontend
npm install
npm run dev             # http://localhost:3000
```

O front nunca chama a API direto do navegador: ele usa as rotas internas
do Next (`/api/*`), que repassam para `http://localhost:3333` (definido em
`frontend/.env.local` → `API_URL`). Por isso não há problema de CORS no
navegador.

## Fluxo

Cadastrar → login automático → dashboard. ✅

## O que foi ajustado

Backend
- CORS movido para ANTES de `express.json()`/rotas em `src/server.ts`
  (antes ele estava depois do `router` e não aplicava).
- `CreateUserService.ts` reconstruído (veio corrompido no .rar): hash da
  senha com bcrypt + checagem de e-mail duplicado.
- Login adicionado: `AuthUserController` + `AuthUserService` (JWT) e rota
  `POST /session`. `JWT_SECRET` adicionado ao `.env`.
- Removido `express-async-errors` (desnecessário no Express 5, que já trata
  erros de async nativamente).

Frontend
- Reestilizado para o tema Hortifruti (verde-folha + laranja-tomate, fundo
  claro, faixa de toldo). Marca: **Nexus Games**.
- Apenas estilo/marca mudaram; a integração já apontava para `/novousuario`
  e `/session`.
