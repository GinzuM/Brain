# Docker e Docker Compose

Comandos do dia a dia para subir, inspecionar, debugar e limpar containers sem encher o disco do servidor.

---

## 1. Gerenciando Containers

Listar containers rodando agora:
```bash
docker ps
```

Listar todos os containers (inclusive os parados):
```bash
docker ps -a
```

Ver logs de um container em tempo real (últimas 100 linhas):
```bash
docker logs -f --tail 100 <nome-ou-id>
```

Entrar no terminal (`bash` ou `sh`) dentro de um container rodando:
```bash
docker exec -it <nome-ou-id> bash
```

Ver consumo de CPU e RAM de todos os containers ao vivo:
```bash
docker stats
```

---

## 2. Docker Compose (O jeito certo de manter serviços)

Subir os serviços em segundo plano (cria containers e redes):
```bash
docker compose up -d
```

Derrubar os containers e redes (mantém os volumes/dados salvos):
```bash
docker compose down
```

Atualizar as imagens e recriar os containers com a versão nova:
```bash
docker compose pull && docker compose up -d
```

Ver logs de todos os serviços do `docker-compose.yml`:
```bash
docker compose logs -f
```

---

## 3. Limpeza de Disco

Ver quanto espaço o Docker está ocupando em imagens, containers e volumes:
```bash
docker system df
```

Apagar containers parados, redes sem uso e imagens órfãs (não apaga volumes com dados):
```bash
docker system prune -f
```

---

## Conexões
* Exemplo real de `docker-compose.yml` em uso: [Subir a UniFi Controller](../../Redes/UniFi/subir-controller-unifi.md)
* Checar espaço em disco no host: [Comandos Essenciais de Sistema](./comandos-essenciais-sistema.md)