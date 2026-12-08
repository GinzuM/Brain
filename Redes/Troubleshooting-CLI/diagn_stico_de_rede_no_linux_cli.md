# Diagnóstico de Rede no Linux (CLI)

Roteiro prático de troubleshooting de rede direto no terminal Linux, indo da placa de rede local até a porta remota e o certificado HTTPS.

*(Para comandos gerais de sistema, serviços, disco e scripts Bash, veja futuramente a pasta `Infra/Linux`).*

---

## 1. Camada Local: Interfaces, IP, Rotas e ARP

Ver todas as interfaces de rede, status (`UP/DOWN`) e endereços IP configurados:
```bash
ip -c a
```

Ver a tabela de roteamento (conferir qual é o `default via` / gateway padrão):
```bash
ip -c r
```

Ver a tabela ARP (IPs e MACs conhecidos na rede local e se estão `REACHABLE` ou `FAILED`):
```bash
ip neigh
```

Descobrir dispositivos ativos na rede local via varredura ARP (excelente pra achar APs, câmeras e roteadores):
```bash
sudo arp-scan --localnet
```

---

## 2. Caminho e Perda de Pacote (`mtr` e `ping`)

O `mtr` junta `ping` + `traceroute` em tempo real e mostra exatamente em qual salto começa a perda de pacote ou o salto de latência:

Gerar um relatório limpo com 10 ciclos para um destino (bom para mandar pra operadora como evidência):
```bash
mtr -rwzc 10 203.0.113.10
```

Rodar o `mtr` interativo ao vivo (sem resolver DNS, mais rápido):
```bash
mtr -n 1.1.1.1
```

Ping básico saindo de uma interface específica (útil quando a máquina tem 2 placas/VPN):
```bash
ping -I eth0 -c 5 8.8.8.8
```

---

## 3. Resolução de Nomes (DNS)

Consultar qual IP um domínio está resolvendo (saída curta e limpa):
```bash
dig +short google.com
```

Testar a resolução perguntando diretamente para um servidor DNS específico (ex: Cloudflare `1.1.1.1` vs seu DNS interno):
```bash
dig @1.1.1.1 google.com
```

Consultar registros específicos (MX de e-mail, TXT de SPF/DKIM, NS):
```bash
dig +short MX dominio.com.br
dig +short TXT dominio.com.br
```

---

## 4. Portas Locais (O que está escutando na máquina)

Ver todas as portas TCP e UDP abertas no servidor e qual processo/serviço está usando cada uma (substitui o antigo `netstat`):
```bash
sudo ss -tulpn
```

Filtrar apenas uma porta específica (ex: ver se o Nginx/Apache tá ouvindo na 443):
```bash
sudo ss -tulpn | grep :443
```

---

## 5. Testar Portas Remotas (`nc` e `nmap`)

Testar rapidamente se uma porta TCP remota está aberta (timeout de 3 segundos):
```bash
nc -zv -w 3 203.0.113.10 443
```

Usar o `nmap` com `--reason` para descobrir se a porta está **`open`**, **`closed`** (voltou `RST`) ou **`filtered`** (firewall dando `DROP` silencioso):
```bash
nmap -Pn -sT -p 80,443,8080 --reason 203.0.113.10
```

---

## 6. Testar HTTP, Headers e Certificado HTTPS (`curl`)

Ver o handshake TLS, validade do certificado e os cabeçalhos HTTP de resposta (`-I` puxa só headers, `-v` mostra o detalhe da conexão):
```bash
curl -Iv https://exemplo.com.br
```

Forçar um teste HTTP apontando um domínio para um IP específico (sem precisar editar `/etc/hosts` — ótimo pra testar migração de servidor):
```bash
curl -Iv --resolve exemplo.com.br:443:203.0.113.10 https://exemplo.com.br
```

---

## Conexões
* Quando precisar abrir os pacotes no detalhe: [Capturando com tcpdump para o Wireshark](../Wireshark/tcpdump-para-wireshark.md)
* Filtros para analisar a captura: [Filtros Essenciais do Wireshark](../Wireshark/filtros-essenciais.md)
* Diagnóstico específico de chamadas: [Troubleshooting VoIP (sngrep e Asterisk)](../VoIP-SIP/troubleshooting-sngrep-wireshark.md)
* *Link futuro:* Administração geral de servidores em `Infra/Linux`