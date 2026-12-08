# PostgreSQL - Comandos Essenciais

Cola rápida para entrar no `psql`, inspecionar bancos/tabelas, fazer backup/restore e criar usuários de aplicação com menor privilégio.

---

## 1. Acesso e Navegação no `psql`

Entrar no console do PostgreSQL localmente como usuário `postgres`:
```bash
sudo -u postgres psql
```

Conectar em um banco remoto:
```bash
psql -h 192.0.2.20 -U meu_usuario -d meu_banco
```

Comandos internos mais usados dentro do `psql`:
* `\l` — Lista todos os bancos de dados.
* `\c nome_banco` — Conecta (muda) para outro banco.
* `\dt` — Lista todas as tabelas do banco atual.
* `\d nome_tabela` — Mostra colunas, tipos e índices de uma tabela.
* `\du` — Lista usuários (roles) e suas permissões.
* `\q` — Sai do `psql`.

---

## 2. Backup e Restore (`pg_dump` e `pg_restore`)

Gerar backup compactado (formato custom `.dump`, mais seguro e rápido de restaurar):
```bash
pg_dump -U postgres -F c -f backup_banco.dump nome_banco
```

Restaurar o backup em um banco já criado:
```bash
pg_restore -U postgres -d nome_banco_novo backup_banco.dump
```

Backup simples em texto SQL puro:
```bash
pg_dump -U postgres nome_banco > backup_banco.sql
```

---

## 3. Menor Privilégio (Nunca rode app como `postgres`)

Crie sempre um usuário específico para a aplicação com acesso restrito apenas ao banco dela:

```sql
CREATE USER app_user WITH PASSWORD 'SenhaForteAqui';
CREATE DATABASE app_db OWNER app_user;
GRANT CONNECT ON DATABASE app_db TO app_user;
```

---

## Conexões
* Segurança de acesso no Supabase (que usa PostgreSQL): [Vercel + Supabase - Segurança](../Web-e-Deploy/vercel-e-supabase-seguranca.md)
* Princípio de menor privilégio: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)