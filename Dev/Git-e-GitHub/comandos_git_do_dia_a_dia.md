# Comandos Git do Dia a Dia

Cola rápida do fluxo básico de Git, branches, `stash` e como desfazer besteira sem entrar em pânico.

---

## 1. Fluxo Diário

Ver o que foi alterado, adicionado ou está sem rastreamento:
```bash
git status
```

Ver exatamente quais linhas mudaram antes de commitar:
```bash
git diff
```

Adicionar todos os arquivos modificados para o próximo commit:
```bash
git add -A
```

Criar o commit com uma mensagem clara:
```bash
git commit -m "feat: adiciona validacao de sessao"
```

Enviar os commits locais para o GitHub:
```bash
git push
```

Puxar atualizações do GitHub antes de começar a mexer (evita conflito bobo):
```bash
git pull
```

---

## 2. Branches e `stash`

Criar uma branch nova e já mudar para ela:
```bash
git checkout -b feat/nova-funcionalidade
```

Voltar para a branch principal (`main`):
```bash
git checkout main
```

Juntar (merge) a branch de teste na `main`:
```bash
git merge feat/nova-funcionalidade
```

Guardar alterações no meio do caminho sem commitar (pra poder trocar de branch ou dar `pull` limpo):
```bash
git stash
```

Trazer de volta o que você guardou no `stash`:
```bash
git stash pop
```

---

## 3. Desfazendo Alterações (Sem Quebrar Tudo)

Descartar mudanças locais de um arquivo específico (volta pro estado do último commit):
```bash
git restore arquivo.txt
```

Desfazer o último commit mantendo os arquivos alterados na sua pasta (ótimo quando errou a mensagem ou esqueceu um arquivo):
```bash
git reset --soft HEAD~1
```

Desfazer um commit que **já foi enviado pro GitHub** de forma segura (cria um novo commit invertendo as mudanças, sem reescrever histórico):
```bash
git revert <HASH-DO-COMMIT>
```

Ver histórico resumido dos últimos commits (e pegar o hash):
```bash
git log --oneline -n 10
```

---

## 4. `.gitignore` Base (Nunca vaze segredos)

Sempre crie um `.gitignore` na raiz de qualquer projeto novo:

```text
# Segredos e variaveis de ambiente
.env
.env.*
*.pem
*.key

# Capturas de rede e backups
*.pcap
*.pcapng
*.backup

# Python e Node
__pycache__/
.venv/
venv/
node_modules/
.next/

# Sistema
.DS_Store
```

---

## Conexões
* Autenticação por chave e boas práticas: [SSH e Boas Práticas no Repositório](./ssh-e-boas-praticas-repo.md)
* Gestão de credenciais: [Hardening e Defesa](../../Seguranca/Fundamentos-IBSEC/hardening-e-defesa.md)