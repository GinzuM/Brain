# Comandos OLT Huawei (GPON)

Guia rápido de comandos CLI para operação e troubleshooting via Guacamole/SSH.

---

## 1. Navegação, Privilégio e Sistema

enable
Entra no modo privilegiado da OLT (habilita comandos de diagnóstico avançado e acesso à configuração).

config
Entra no modo de configuração global (necessário para acessar interfaces GPON, alterar configs ou rodar alguns displays específicos).

quit
Volta um nível na hierarquia de menus (por exemplo, sai de uma interface GPON e volta para o modo config).

return
Sai direto de qualquer subnível e volta imediatamente para o modo privilegiado (enable).

scroll
Desativa ou controla a paginação automática ("---- More ----"), útil quando você quer listar muitas ONUs ou logs sem ficar apertando espaço toda hora. (Para desativar de vez na sessão: scroll 512 ou undo smart).

display board 0
Mostra todas as placas instaladas no chassi (frame 0), incluindo o slot, modelo da placa (GPON, controle, uplink) e se está normal, offline ou com falha.

display cpu 0/X
Mostra o uso atual de CPU da placa especificada no slot X (útil para checar sobrecarga na placa controladora ou de serviço).

display memory 0/X
Mostra o percentual de uso de memória RAM da placa no slot X.

display temperature 0
Exibe a temperatura atual das placas do chassi para checar superaquecimento.

display current-configuration
Mostra toda a configuração que está rodando atualmente na memória da OLT. (Pode filtrar por seção, ex: display current-configuration ont 0/1/0 10).

save
Salva a configuração atual da memória RAM para a memória flash. Sem isso, qualquer alteração feita se perde se a OLT reiniciar.

---

## 2. Descoberta e Busca de ONUs

display ont autofind all
Lista todas as ONUs conectadas na fibra que estão ligadas, com sinal chegando, mas ainda não foram provisionadas/autorizadas na OLT. Mostra o F/S/P (Frame/Slot/Port) e o Serial Number (SN).

display ont info by-sn <SERIAL>
Procura uma ONU em toda a OLT usando o Serial Number (ex: 48575443XXXXXXXX). Retorna exatamente em qual Frame/Slot/Port e ONT-ID ela está cadastrada, além do status.

display ont info by-desc <DESCRICAO>
Procura uma ONU pela descrição cadastrada (geralmente nome do cliente ou código de contrato).

display ont info by-mac <MAC>
Localiza qual ONU está aprendendo determinado endereço MAC (formato xxxx-xxxx-xxxx) na rede.

interface gpon 0/<SLOT>
Entra na placa GPON do slot especificado para rodar comandos diretos nas portas daquela placa.

display ont info summary <PORTA>
(Dentro da interface GPON) Lista um resumo de todas as ONUs cadastradas naquela porta: ID, status (online/offline), último motivo de queda (Last down cause), tempo online e descrição.

display ont info <PORTA> <ONT-ID>
(Dentro da interface GPON) Mostra o raio-X completo de uma ONU específica: SN, descrição, status de controle, status de execução, perfis (line-profile e srv-profile) e motivo da última desconexão.

---

## 3. Diagnóstico Óptico, Histórico e Firmware

display ont optical-info <PORTA> <ONT-ID>
(Dentro da interface GPON) Exibe os parâmetros ópticos em tempo real: potência de recepção na ONU (Rx), potência de transmissão (Tx), potência recebida pela OLT (OLT Rx), temperatura do transceiver, voltagem e corrente de bias.
Referência rápida de sinal Rx na ONU:
- -15 dBm a -24 dBm: Ideal
- -25 dBm a -27 dBm: Atenção (conector sujo, emenda ruim ou fibra dobrada)
- Abaixo de -28 dBm: Crítico (perda de pacote ou queda constante)

display ont optical-info <PORTA> all
(Dentro da interface GPON) Lista o sinal óptico de todas as ONUs online daquela porta de uma vez só. Excelente para identificar se um problema de atenuação é geral na porta/splitter ou só em um cliente.

display ont register-info <PORTA> <ONT-ID>
(Dentro da interface GPON) Mostra o histórico das últimas quedas e reconexões da ONU, com data, hora e o motivo (ex: dying-gasp = falta de energia na casa do cliente; LOSi/LOBi = rompimento ou perda de sinal óptico).

display ont version <PORTA> <ONT-ID>
(Dentro da interface GPON) Exibe o fabricante (Vendor ID), modelo exato do equipamento, versão de hardware e versão de firmware da ONU.

display port state <PORTA>
(Dentro da interface GPON) Verifica o estado físico da porta GPON na placa da OLT (se está ativa/online, potência do módulo SFP da OLT e se o laser está ligado).

---

## 4. Tráfego, MACs, VLANs e Service-Ports

display service-port port 0/<SLOT>/<PORTA> ont <ONT-ID>
Mostra todos os service-ports (fluxos de serviço/VLANs) vinculados a uma ONU específica, indicando o índice do service-port, VLAN externa (S-VLAN), VLAN interna (C-VLAN), GEM port e se o estado está UP ou DOWN.

display mac-address port 0/<SLOT>/<PORTA> ont <ONT-ID>
Mostra os endereços MAC que a OLT está aprendendo atrás daquela ONU (ex: roteador do cliente, computador ou PPPoE). Muito útil para confirmar se o equipamento do cliente está comunicando na camada 2.

display mac-address service-port <INDEX>
Mostra os endereços MAC aprendidos especificamente dentro de um service-port (usando o número de índice retornado no comando display service-port).

display ont port state <PORTA> <ONT-ID> eth-port all
(Dentro da interface GPON) Mostra o status das portas LAN (Ethernet) da ONU: se o cabo de rede está conectado (up/down), velocidade negociada (100M/1000M) e duplex.

display ont wan-info <PORTA> <ONT-ID>
(Dentro da interface GPON) Quando a ONU opera em modo router (e suporta OMCI/TR-069), mostra as interfaces WAN configuradas, IP recebido, gateway e status da conexão.

display ont ipconfig <PORTA> <ONT-ID>
(Dentro da interface GPON) Exibe a configuração de IP de gerência da ONU (útil quando precisa conferir se a ONU pegou IP de gerência via DHCP ou estático).

display statistics ont <PORTA> <ONT-ID>
(Dentro da interface GPON) Mostra contadores de pacotes enviados/recebidos e, principalmente, erros de pacote (descartes, erros de CRC/BIP) para diagnosticar lentidão ou perda de pacote.

---

## 5. Manutenção, Reset e Ações Corretivas

ont reset <PORTA> <ONT-ID>
(Dentro da interface GPON) Reinicia remotamente a ONU especificada. Equivalente a tirar da tomada e ligar de novo.

ont deactivate <PORTA> <ONT-ID>
(Dentro da interface GPON) Desativa logicamente a ONU sem apagar o cadastro dela na OLT (útil para testes ou bloqueio temporário de ONU que está gerando loop/rogue).

ont activate <PORTA> <ONT-ID>
(Dentro da interface GPON) Reativa uma ONU que foi desativada anteriormente.

undo service-port <INDEX>
(No modo config) Remove o service-port especificado pelo índice. Necessário rodar isso antes de deletar uma ONU, pois a OLT não deixa apagar a ONU enquanto houver service-port preso a ela.

ont delete <PORTA> <ONT-ID>
(Dentro da interface GPON) Apaga completamente o cadastro/provisionamento da ONU na OLT.

port laser-switch <PORTA> off
(Dentro da interface GPON) Desliga o laser da porta GPON. (Para ligar novamente: port laser-switch <PORTA> on). Usar com cuidado pois derruba todos os clientes daquela porta.

---

## 6. Alarmes e Logs

display alarm active all
Lista todos os alarmes ativos no momento em toda a OLT (placas fora, portas em LOS, temperatura alta, fonte de energia, etc.).

display alarm history all list
Mostra o histórico recente de alarmes que ocorreram e já foram normalizados.

display logbuffer
Exibe o buffer de logs recentes da OLT (comandos executados, eventos de sistema, quedas de link e erros).
