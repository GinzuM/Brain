# FortiGate - CLI e Diagnóstico Rápido

Comandos essenciais no terminal do FortiGate (SSH ou console da interface web) para conferir saúde do equipamento, rotas e descobrir exatamente qual política está bloqueando um pacote.

---

## 1. Sistema, Interfaces e Rotas

Ver versão do FortiOS, modelo, serial e status de licenças:
```text
get system status
```

Ver uso de CPU, memória e uptime:
```text
get system performance status
```

Listar todas as interfaces com IP e status (UP/DOWN):
```text
get system interface physical
```

Ver a tabela de roteamento ativa (rotas estáticas, conectadas, BGP/OSPF):
```text
get router info routing-table all
```

Ver especificamente qual rota o FortiGate vai usar para chegar em um IP:
```text
get router info routing-table details 203.0.113.10
```

---

## 2. Sniffer de Pacotes (Equivalente ao `tcpdump`)

O `diagnose sniffer packet` mostra o tráfego passando em tempo real. O nível `4` mostra a interface de entrada/saída, IP e porta (o mais útil no dia a dia):

Capturar pacotes de um IP específico em qualquer interface:
```text
diagnose sniffer packet any 'host 203.0.113.10' 4 0 l
```

Capturar apenas um IP e porta específicos (ex: HTTPS):
```text
diagnose sniffer packet any 'host 203.0.113.10 and port 443' 4 0 l
```

*(Aperte `Ctrl + C` para parar).*

---

## 3. Debug Flow (O comando que mata qualquer dúvida de bloqueio)

Quando você quer saber **exatamente** qual regra/política (ID) aceitou ou dropou um pacote, e se houve NAT:

```text
diagnose debug reset
diagnose debug flow filter addr 203.0.113.10
diagnose debug flow show function-name enable
diagnose debug flow trace start 20
diagnose debug enable
```

*(O `20` limita a 20 pacotes para não travar a tela. Ele vai imprimir linha por linha: interface de entrada, rota escolhida, `allowed by Policy-ID X` ou `denied by forward policy check`).*

**Sempre desative o debug quando terminar:**
```text
diagnose debug disable
diagnose debug reset
```

---

## 4. Ping e Sessões Ativas

Testar ping direto do FortiGate (dá pra escolher o IP de origem com `execute ping-options source <IP>`):
```text
execute ping 8.8.8.8
```

Limpar filtros e ver sessões ativas de um IP específico na tabela de conexões:
```text
diagnose sys session filter clear
diagnose sys session filter dst 203.0.113.10
diagnose sys session list
```

---

## Conexões
* Entender as políticas que aparecem no Debug Flow: [Políticas, NAT e Perfis](./politicas-nat-e-perfis.md)
* Comparar com captura no Linux: [tcpdump para Wireshark](../../Redes/Wireshark/tcpdump-para-wireshark.md)