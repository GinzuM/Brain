# Vercel + Supabase - Checklist de Segurança

Cuidados obrigatórios ao colocar um projeto Next.js/Web com Supabase em produção na Vercel (especialmente projetos comerciais, dashboards ou SSO).

---

## 1. Chaves no `.env` (`NEXT_PUBLIC_` vs. Server-Side)

* **`NEXT_PUBLIC_SUPABASE_ANON_KEY`:** Tudo que começa com `NEXT_PUBLIC_` vai empacotado pro navegador do usuário (qualquer um vê no DevTools). Ela só é segura **se o RLS estiver ativado e bem configurado** no banco.
* **`SUPABASE_SERVICE_ROLE_KEY`:** Essa chave **passa por cima de todo o RLS** e tem poder de admin total no banco.
  * **Jamais** coloque o prefixo `NEXT_PUBLIC_` nela.
  * **Nunca** suba pro Git.
  * Use **apenas** no backend (API Routes / Server Actions / Edge Functions) quando realmente precisar de privilégio elevado.

---

## 2. Row Level Security (RLS) no Supabase

Sem RLS ligado, qualquer pessoa que pegar sua `URL` e `anon key` no navegador consegue ler, editar ou apagar tabelas inteiras direto pela API REST do Supabase.

* **Regra de ouro:** Ative o **RLS em 100% das tabelas** do schema `public`.
* Crie políticas explícitas para `SELECT`, `INSERT`, `UPDATE` e `DELETE` travando pelo dono do registro (`auth.uid()`).

Exemplo rápido de política em SQL (usuário só lê os próprios dados):
```sql
ALTER TABLE public.perfis ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Usuario le apenas proprio perfil"
ON public.perfis
FOR SELECT
USING (auth.uid() = user_id);
```

---

## 3. Proteção de Rotas, Login e SSO

* **Nunca confie só em redirect no front-end:** Esconder um botão ou dar `router.push('/login')` no React não protege nada — o usuário pode chamar a API direto pelo `curl` ou inspecionar o bundle.
* **Valide sempre no servidor:** Verifique a sessão/JWT no **Middleware** do Next.js e dentro das **API Routes / Server Actions** antes de retornar qualquer dado sensível ou conteúdo pago.
* **URLs de Redirect (Auth):** No painel do Supabase (*Authentication → URL Configuration*), cadastre apenas os domínios exatos de produção e `localhost` (nunca deixe curingas abertos demais).

---

## Conexões
* Boas práticas de Next.js: [Node.js e Next.js Básico](../Backend-e-Banco/nodejs-e-nextjs-basico.md)
* Comandos de banco: [PostgreSQL - Comandos Essenciais](../Backend-e-Banco/postgresql-comandos-essenciais.md)
* Fundamentos de menor privilégio: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)