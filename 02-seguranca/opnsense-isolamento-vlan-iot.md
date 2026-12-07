---
titulo: "OPNsense — Isolamento de VLAN IoT e Câmeras"
area: "seguranca"
tags: [opnsense, firewall, vlan, iot, hardening, seguranca]
---

# OPNsense — Isolamento de VLAN IoT e Câmeras

## Objetivo
Mitigar riscos de movimentação lateral caso um dispositivo IoT ou câmera IP seja comprometido, impedindo que ele alcance a LAN administrativa ou servidores internos.

## Pré-requisito: Alias RFC1918
Criar um alias do tipo `Network(s)` chamado `RFC1918_Privadas` contendo:
* `10.0.0.0/8`
* `172.16.0.0/12`
* `192.168.0.0/16`

## Ordem de Regras na Interface VLAN IoT (Top-Down)
| Ordem | Ação | Origem | Destino | Porta / Protocolo | Motivo |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **1** | **Allow** | `IoT net` | `IoT address` (Firewall) | UDP/TCP `53`, UDP `123` | Permitir apenas DNS e NTP locais |
| **2** | **Block** | `IoT net` | `RFC1918_Privadas` | Any | Bloquear acesso a todas as outras VLANs e à gerência do firewall |
| **3** | **Allow** | `IoT net` | `Any` (WAN) | Estritamente necessárias (ex: `443`) | Liberar saída para Internet com menor privilégio |

> **Atenção:** Se o dispositivo (como câmera local) não precisar de acesso à nuvem, remover a Regra 3 e manter a VLAN 100% isolada da WAN.

## Notas Relacionadas
* [[unifi-discovery-e-canais]]
* [[diagnostico-bloqueios-nmap-wireshark]]
