# Python - Ambiente Virtual e APIs

Boas práticas para não sujar o Python do sistema no Ubuntu, gerenciar dependências e estruturar APIs (Flask/FastAPI) prontas para rodar local ou na Vercel.

---

## 1. Ambiente Virtual (`venv`)

Nunca instale bibliotecas de projeto direto no Python global do Linux. Crie sempre um `venv` dentro da pasta do projeto:

Criar o ambiente virtual:
```bash
python3 -m venv .venv
```

Ativar o ambiente virtual (Linux/macOS):
```bash
source .venv/bin/activate
```

Sair do ambiente virtual quando terminar:
```bash
deactivate
```

---

## 2. Dependências (`requirements.txt`)

Salvar todas as bibliotecas instaladas no projeto:
```bash
pip freeze > requirements.txt
```

Instalar as dependências em outra máquina ou servidor:
```bash
pip install -r requirements.txt
```

---

## 3. Variáveis de Ambiente (`.env`)

Use `python-dotenv` para carregar chaves de API (OpenAI, Gemini, banco de dados) sem escrever segredos no código:

```python
import os
from dotenv import load_dotenv

load_dotenv()
API_KEY = os.getenv("API_KEY")
```

*(Lembre de adicionar `.env` e `.venv/` no `.gitignore`).*

---

## 4. Cuidados com Deploy Serverless (ex: Vercel)

* **Sem estado em memória (Stateless):** Funções serverless sobem e morrem rápido. Não salve histórico de conversa ou arquivos locais em variáveis globais ou no disco — guarde o estado no cliente ou num banco de dados (Supabase/Redis).
* **Timeouts:** Chamadas de API de IA podem demorar. Sempre configure timeouts explícitos nas requisições externas e trate erros HTTP (`try/except`) para devolver JSON limpo em vez de `500` seco.

---

## Conexões
* Ignorar `.venv/` e `.env` no Git: [Comandos Git do Dia a Dia](../Git-e-GitHub/comandos-git-dia-a-dia.md)
* Rodar um script Python como serviço no Linux: [Systemd, Logs e Serviços](../../Linux/Administracao/systemd-logs-e-servicos.md)