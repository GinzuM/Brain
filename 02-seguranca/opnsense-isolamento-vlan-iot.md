# OPNsense - Isolar VLAN de IoT e Câmeras

Dispositivo IoT e câmera IP não podem enxergar a LAN principal nem a gerência do firewall.

Primeiro cria um Alias de rede chamado `RFC1918_Privadas` com as faixas privadas:
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

Ordem das regras na interface da VLAN IoT (de cima pra baixo):
1. Allow: `IoT net` -> `IoT address` nas portas 53 (DNS) e 123 (NTP), se precisar resolver nome/hora local.
2. Block: `IoT net` -> `RFC1918_Privadas` (corta comunicação com qualquer outra VLAN interna e com a interface web do firewall).
3. Allow: `IoT net` -> `Any` na WAN só nas portas necessárias (ex: 443). Se for câmera local sem nuvem, nem cria essa regra.

Ver também: [[unifi-discovery-e-canais]]
#seguranca #opnsense #firewall #iot
