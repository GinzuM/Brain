# Vercel + Supabase - Checklist de segurança

Chaves no `.env`:
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: vai pro navegador, então só é segura se o RLS estiver ligado e configurado.
- `SUPABASE_SERVICE_ROLE_KEY`: passa por cima de todo o RLS. Jamais colocar prefixo `NEXT_PUBLIC_` e nunca subir pro Git. Só usar no backend/API Route.

Row Level Security (RLS):
- Ligar em todas as tabelas do schema `public` e travar `SELECT/INSERT/UPDATE/DELETE` pelo `auth.uid()`. Sem isso, qualquer pessoa pega a `anon key` no DevTools e lê ou altera o banco inteiro pela API REST.

Login / SSO / conteúdo pago:
- Não segurar acesso só com redirect no front-end. Sempre validar a sessão/JWT no servidor (Middleware ou API) antes de liberar a página ou os dados.

#dev #supabase #vercel #seguranca
