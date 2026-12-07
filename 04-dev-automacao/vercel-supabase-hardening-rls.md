---
titulo: "Hardening — Vercel + Supabase (RLS e Chaves)"
area: "dev"
tags: [vercel, supabase, seguranca, rls, sso, web, dev]
---

# Hardening — Vercel + Supabase

## 1. Separação Estrita de Chaves (`.env`)
| Variável | Exposição | Regra de Segurança |
| :--- | :--- | :--- |
| **`NEXT_PUBLIC_SUPABASE_ANON_KEY`** | Client-side (Navegador) | Segura **somente** quando todas as tabelas possuem RLS ativo e restritivo. |
| **`SUPABASE_SERVICE_ROLE_KEY`** | Server-side apenas | Ignora completamente o RLS. **Nunca** usar prefixo `NEXT_PUBLIC_` e nunca commitar no Git. |

## 2. Row Level Security (RLS) Obrigatório
* Habilitar RLS em **todas** as tabelas do schema `public`.
* Criar políticas explícitas vinculadas a `auth.uid()` para `SELECT`, `INSERT`, `UPDATE` e `DELETE`.
* Sem RLS, qualquer usuário com a `anon key` (que é pública no front-end) consegue consultar ou modificar registros diretamente pela API REST do Supabase.

## 3. Controle de Acesso & SSO Hub
* Nunca depender apenas de redirecionamento no front-end (JavaScript) para proteger conteúdo pago ou rotas administrativas.
* Validar a sessão/token JWT sempre no **servidor** (Middleware / API Route / Server Component) antes de retornar dados sensíveis.

## Notas Relacionadas
* [[opnsense-isolamento-vlan-iot]]
