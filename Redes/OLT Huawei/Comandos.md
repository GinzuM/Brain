# Comandos OLT Huawei (GPON)

Guia rápido de comandos CLI para operação e troubleshooting via Guacamole/SSH.

---

## 1. Navegação, Privilégio e Sistema

Entra no modo privilegiado da OLT (habilita comandos de diagnóstico avançado e acesso à configuração):
```text
enable
```

Entra no modo de configuração global (necessário para acessar interfaces GPON, alterar configs ou rodar alguns displays específicos):
```text
config
```

Volta um nível na hierarquia de menus (por exemplo, sai de uma interface GPON e volta para o modo config):
```text
quit
```

Sai direto de qualquer subnível e volta imediatamente para o modo privilegiado (`enable`):
```text
return
```

Desativa ou controla a paginação automática (`---- More ----`), útil quando você quer listar muitas ONUs ou logs sem ficar apertando espaço toda hora (ou use `scroll 512` / `undo smart`):
```text
scroll
```

Mostra todas as placas instaladas no chassi (frame 0), incluindo o slot, modelo da placa (GPON, controle, uplink) e se está normal, offline ou com falha:
```text
display board 0
```

Mostra o uso atual de CPU da placa especificada no slot `X` (útil para checar sobrecarga na placa controladora ou de serviço):
```text
display cpu 0/X
```

Mostra o percentual de uso de memória RAM da placa no slot `X`:
```text
display memory 0/X
```

Exibe a temperatura atual das placas do chassi para checar superaquecimento:
```text
display temperature 0
```

Mostra toda a configuração que está rodando atualmente na memória da OLT (pode filtrar por seção, ex: `display current-configuration ont 0/1/0 10`):
```text
display current-configuration
```

Salva a configuração atual da memória RAM para a memória flash (sem isso, qualquer alteração feita se perde se a OLT reiniciar):
```text
save
```

---

## 2. Descoberta e Busca de ONUs

Lista todas as ONUs conectadas na fibra que estão ligadas, com sinal chegando, mas ainda não foram provisionadas/autorizadas na OLT (mostra F/S/P e Serial Number):
```text
display ont autofind all
```

Procura uma ONU em toda a OLT usando o Serial Number (ex: `48575443XXXXXXXX`), retornando Frame/Slot/Port, ONT-ID e status:
```text
display ont info by-sn <SERIAL>
```

Procura uma ONU pela descrição cadastrada (geralmente nome do cliente ou código de contrato):
```text
display ont info by-desc <DESCRICAO>
```

Localiza qual ONU está aprendendo determinado endereço MAC (formato `xxxx-xxxx-xxxx`) na rede:
```text
display ont info by-mac <MAC>
```

Entra na placa GPON do slot especificado para rodar comandos diretos nas portas daquela placa:
```text
interface gpon 0/<SLOT>
```

*(Dentro da interface GPON)* Lista um resumo de todas as ONUs cadastradas naquela porta: ID, status (online/offline), último motivo de queda (`Last down cause`), tempo online e descrição:
```text
display ont info summary <PORTA>
```

*(Dentro da interface GPON)* Mostra o raio-X completo de uma ONU específica: SN, descrição, status de controle, status de execução, perfis (`line-profile` e `srv-profile`) e motivo da última desconexão:
```text
display ont info <PORTA> <ONT-ID>
```

---

## 3. Diagnóstico Óptico, Histórico e Firmware

*(Dentro da interface GPON)* Exibe os parâmetros ópticos em tempo real: potência de recepção na ONU (Rx), transmissão (Tx), potência recebida pela OLT (OLT Rx), temperatura do transceiver, voltagem e corrente de bias:
```text
display ont optical-info <PORTA> <ONT-ID>
```
> **Referência rápida de sinal Rx na ONU:**
> - `-15 dBm` a `-24 dBm`: Ideal
> - `-25 dBm` a `-27 dBm`: Atenção (conector sujo, emenda ruim ou fibra dobrada)
> - Abaixo de `-28 dBm`: Crítico (perda de pacote ou queda constante)

*(Dentro da interface GPON)* Lista o sinal óptico de todas as ONUs online daquela porta de uma vez só (excelente para identificar se a atenuação é geral na porta/splitter ou só em um cliente):
```text
display ont optical-info <PORTA> all
```

*(Dentro da interface GPON)* Mostra o histórico das últimas quedas e reconexões da ONU, com data, hora e motivo (`dying-gasp` = falta de energia; `LOSi/LOBi` = rompimento ou perda de sinal óptico):
```text
display ont register-info <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Exibe o fabricante (Vendor ID), modelo exato do equipamento, versão de hardware e versão de firmware da ONU:
```text
display ont version <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Verifica o estado físico da porta GPON na placa da OLT (se está ativa/online, potência do módulo SFP da OLT e se o laser está ligado):
```text
display port state <PORTA>
```

---

## 4. Tráfego, MACs, VLANs e Service-Ports

Mostra todos os service-ports (fluxos de serviço/VLANs) vinculados a uma ONU específica, indicando índice, S-VLAN, C-VLAN, GEM port e se está UP ou DOWN:
```text
display service-port port 0/<SLOT>/<PORTA> ont <ONT-ID>
```

Mostra os endereços MAC que a OLT está aprendendo atrás daquela ONU (ex: roteador do cliente, computador ou PPPoE) para confirmar comunicação em camada 2:
```text
display mac-address port 0/<SLOT>/<PORTA> ont <ONT-ID>
```

Mostra os endereços MAC aprendidos especificamente dentro de um service-port (usando o número de índice retornado no `display service-port`):
```text
display mac-address service-port <INDEX>
```

*(Dentro da interface GPON)* Mostra o status das portas LAN (Ethernet) da ONU: cabo conectado (`up/down`), velocidade negociada (`100M/1000M`) e duplex:
```text
display ont port state <PORTA> <ONT-ID> eth-port all
```

*(Dentro da interface GPON)* Quando a ONU opera em modo router (e suporta OMCI/TR-069), mostra as interfaces WAN configuradas, IP recebido, gateway e status da conexão:
```text
display ont wan-info <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Exibe a configuração de IP de gerência da ONU (útil para conferir se pegou IP via DHCP ou estático):
```text
display ont ipconfig <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Mostra contadores de pacotes enviados/recebidos e erros de pacote (descartes, erros de CRC/BIP) para diagnosticar lentidão ou perda de pacote:
```text
display statistics ont <PORTA> <ONT-ID>
```

---

## 5. Manutenção, Reset e Ações Corretivas

*(Dentro da interface GPON)* Reinicia remotamente a ONU especificada (equivalente a tirar da tomada e ligar de novo):
```text
ont reset <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Desativa logicamente a ONU sem apagar o cadastro dela na OLT (útil para testes ou bloqueio temporário de ONU gerando loop/rogue):
```text
ont deactivate <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Reativa uma ONU que foi desativada anteriormente:
```text
ont activate <PORTA> <ONT-ID>
```

*(No modo config)* Remove o service-port especificado pelo índice (necessário rodar antes de deletar uma ONU):
```text
undo service-port <INDEX>
```

*(Dentro da interface GPON)* Apaga completamente o cadastro/provisionamento da ONU na OLT:
```text
ont delete <PORTA> <ONT-ID>
```

*(Dentro da interface GPON)* Desliga o laser da porta GPON (para ligar novamente: `port laser-switch <PORTA> on`). Usar com cuidado pois derruba todos os clientes daquela porta:
```text
port laser-switch <PORTA> off
```

---

## 6. Alarmes e Logs

Lista todos os alarmes ativos no momento em toda a OLT (placas fora, portas em LOS, temperatura alta, fonte de energia, etc.):
```text
display alarm active all
```

Mostra o histórico recente de alarmes que ocorreram e já foram normalizados:
```text
display alarm history all list
```

Exibe o buffer de logs recentes da OLT (comandos executados, eventos de sistema, quedas de link e erros):
```text
display logbuffer
```

