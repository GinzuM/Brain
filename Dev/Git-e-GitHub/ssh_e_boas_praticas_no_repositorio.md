# SSH e Boas Práticas no Repositório (GitHub)

Como configurar o GitHub via chave SSH (pra nunca mais digitar token/senha no `git push`) e manter o histórico limpo e seguro.

---

## 1. Configurar Git no PC (Primeira vez)

Definir seu nome e e-mail nos commits:
```bash
git config --global user.name "Ginzu"
git config --global user.email "seu-email@dominio.com"
```

Definir `main` como nome padrão de branch nova:
```bash
git config --global init.defaultBranch main
```

---

## 2. Conectar no GitHub via SSH

1. Gere sua chave `ed25519` (se ainda não tiver — veja [SSH, Chaves e Hardening](../../Linux/Administracao/ssh-chaves-e-hardening.md)).
2. Copie o conteúdo da chave pública:
```bash
cat ~/.ssh/id_ed25519.pub
```
3. No GitHub, vá em **Settings → SSH and GPG keys → New SSH key** e cole a chave pública.
4. Teste se autenticou direito:
```bash
ssh -T git@github.com
```

Trocar um repositório já clonado de HTTPS para SSH:
```bash
git remote set-url origin git@github.com:GinzuM/nome-do-repo.git
```

Conferir qual URL remota está configurada:
```bash
git remote -v
```

---

## 3. Padrão Limpo de Commits (Conventional Commits)

Usar prefixos curtos deixa o histórico fácil de ler depois:
* `feat:` — nova funcionalidade ou arquivo importante
* `fix:` — correção de bug ou erro
* `docs:` — documentação, README, notas
* `refactor:` — melhoria no código sem mudar o comportamento
* `chore:` — manutenção, limpeza, atualização de dependências

---

## 4. Subiu senha ou `.env` por acidente?

Se você deu `git push` com uma chave de API, senha ou `.env`:
1. **Revogue e gere uma chave nova imediatamente** no painel do serviço (Supabase, OpenAI, Vercel, etc.). Só apagar o arquivo num commit seguinte **não** resolve, porque a senha continua visível no histórico do Git.
2. Remova o arquivo do rastreamento do Git (mantendo na sua máquina) e coloque no `.gitignore`:
```bash
git rm --cached .env
```

---

## Conexões
* Comandos diários: [Comandos Git do Dia a Dia](./comandos-git-dia-a-dia.md)
* Como gerar e proteger chaves SSH: [SSH, Chaves e Hardening](../../Linux/Administracao/ssh-chaves-e-hardening.md)