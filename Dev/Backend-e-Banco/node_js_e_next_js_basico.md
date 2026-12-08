# Node.js e Next.js Básico

Comandos essenciais para gerenciar versões do Node no Linux (`nvm`), rodar projetos e não confundir o que roda no servidor com o que vai pro navegador no Next.js.

---

## 1. Gerenciar Versões do Node com `nvm`

Evite instalar Node velho direto pelo `apt`. Com o `nvm` você troca de versão por projeto em segundos:

Instalar e ativar a versão LTS mais recente:
```bash
nvm install --lts
nvm use --lts
```

Listar versões instaladas e conferir a atual:
```bash
nvm ls
node -v
```

---

## 2. Comandos `npm` do Dia a Dia

Instalar dependências exatamente como estão no `package-lock.json` (melhor para CI/deploy):
```bash
npm ci
```

Rodar em modo desenvolvimento:
```bash
npm run dev
```

Gerar build de produção (sempre rode antes de subir pra ver se tem erro de TypeScript/build):
```bash
npm run build
```

Auditar vulnerabilidades conhecidas nas dependências:
```bash
npm audit
```

---

## 3. Next.js (App Router): Server vs. Client

* **Server Components (padrão):** Rodam **só no servidor**. Podem acessar banco de dados e variáveis secretas do `.env` sem vazar nada pro navegador.
* **Client Components (`"use client"` no topo):** Rodam no navegador (obrigatórios para `useState`, `useEffect`, cliques e interatividade). Nunca importe chaves secretas aqui.
* **API Routes (`app/api/.../route.ts`):** Endpoints de backend dentro do próprio Next.js — lugar certo para validar sessão, chamar APIs externas com chave privada e falar com o banco usando privilégio server-side.

---

## Conexões
* Segurança de chaves e RLS na Vercel: [Vercel + Supabase - Segurança](../Web-e-Deploy/vercel-e-supabase-seguranca.md)
* Testar rotas de API: [HTTP, APIs e Debug](../Web-e-Deploy/http-apis-e-debug.md)