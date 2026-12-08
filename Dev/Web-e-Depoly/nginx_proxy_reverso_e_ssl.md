# Nginx - Proxy Reverso e SSL (HTTPS)

Como publicar aplicações rodando localmente (Node, Python, Docker na porta `3000`/`5000`/`8080`) atrás do Nginx com domínio próprio e certificado HTTPS gratuito via Let's Encrypt.

---

## 1. Estrutura de Proxy Reverso

Crie um arquivo em `/etc/nginx/sites-available/meu-app`:

```nginx
server {
    listen 80;
    server_name app.meudominio.com.br;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        # Headers obrigatorios para o app saber o IP real do cliente e suportar WebSocket
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Ativar o site criando o link simbólico em `sites-enabled`:
```bash
sudo ln -s /etc/nginx/sites-available/meu-app /etc/nginx/sites-enabled/
```

---

## 2. Validar e Recarregar o Nginx

**Sempre** teste a sintaxe antes de recarregar (se tiver erro de ponto e vírgula, ele avisa sem derrubar os outros sites):
```bash
sudo nginx -t
```

Recarregar sem derrubar conexões ativas:
```bash
sudo systemctl reload nginx
```

Ver logs de erro em tempo real quando der `502 Bad Gateway` ou `504`:
```bash
sudo tail -f /var/log/nginx/error.log
```

*(Dica: `502 Bad Gateway` quase sempre significa que o Nginx está funcionando, mas o seu app na porta `3000` caiu ou não está escutando).*

---

## 3. Ativar HTTPS Grátis com Certbot (Let's Encrypt)

Instalar o Certbot e o plugin do Nginx no Ubuntu:
```bash
sudo apt install -y certbot python3-certbot-nginx
```

Gerar o certificado e já configurar o redirecionamento automático de HTTP → HTTPS:
```bash
sudo certbot --nginx -d app.meudominio.com.br
```

Testar se a renovação automática está funcionando:
```bash
sudo certbot renew --dry-run
```

---

## Conexões
* Liberar portas 80 e 443 no servidor: [Firewall UFW](../../Linux/Administracao/firewall-ufw.md)
* Subir apps em containers atrás do Nginx: [Docker e Docker Compose](../../Linux/Administracao/docker-e-compose.md)