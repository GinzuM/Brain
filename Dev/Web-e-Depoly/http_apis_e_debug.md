# HTTP, APIs e Debug

Cola rápida dos códigos HTTP que mais aparecem no dia a dia, como testar endpoints pelo terminal com `curl` e como não quebrar a cabeça com CORS.

---

## 1. Códigos HTTP (Tradução Rápida)

* **2xx (Deu bom):**
  * `200 OK` — Requisição aceita e respondida.
  * `201 Created` — Recurso criado com sucesso (comum em `POST`).
  * `204 No Content` — Deu certo, mas não tem corpo na resposta (comum em `DELETE`).
* **3xx (Redirecionamento):**
  * `301` / `302` — Redirecionamento permanente / temporário (ex: HTTP → HTTPS).
* **4xx (Erro do Cliente / Quem chamou):**
  * `400 Bad Request` — JSON malformado ou campo obrigatório faltando.
  * `401 Unauthorized` — Faltou autenticar (token ausente, expirado ou inválido).
  * `403 Forbidden` — Você está autenticado, mas não tem permissão para acessar isso.
  * `404 Not Found` — Rota ou registro não existe.
  * `429 Too Many Requests` — Rate limit estourado (muitas requisições rápido demais).
* **5xx (Erro do Servidor / Backend):**
  * `500 Internal Server Error` — Exceção não tratada no código do servidor (olhe os logs!).
  * `502 Bad Gateway` — Proxy reverso (Nginx/Vercel) não conseguiu falar com o backend.
  * `504 Gateway Timeout` — O backend demorou demais pra responder e o proxy desistiu.

---

## 2. Testando APIs com `curl`

Fazer um `GET` simples vendo cabeçalhos e resposta:
```bash
curl -i https://api.exemplo.com.br/status
```

Fazer um `POST` enviando JSON e token Bearer de autenticação:
```bash
curl -X POST https://api.exemplo.com.br/v1/itens \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer SEU_TOKEN_AQUI" \
  -d '{"nome": "teste", "ativo": true}'
```

Formatar a saída JSON bonito no terminal usando `jq`:
```bash
curl -s https://api.exemplo.com.br/status | jq .
```

---

## 3. CORS sem Dor de Cabeça

O **CORS** é uma trava do **navegador** (não existe no `curl` nem no Postman) que impede um site no domínio A de fazer requisições para uma API no domínio B sem permissão explícita do servidor.

* Em APIs com login/cookies/tokens, **nunca** use `Access-Control-Allow-Origin: *` junto com credenciais.
* Libere explicitamente apenas os domínios do seu front-end (ex: `https://meuapp.com.br` e `http://localhost:3000` em dev).

---

## Conexões
* Testes de certificado TLS e `--resolve` com `curl`: [Diagnóstico de Rede no Linux (CLI)](../../Redes/Troubleshooting-CLI/diagnostico-rede-linux.md)
* Proxy reverso para APIs: [Nginx - Proxy Reverso e SSL](./nginx-proxy-reverso-e-ssl.md)