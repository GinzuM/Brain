# Ginzu Brain

Segundo cérebro técnico para consulta rápida de comandos, arquiteturas, troubleshooting e anotações de campo em Infraestrutura, Redes, Segurança, Linux, Dev e Homelab.

Compatível com **Obsidian** e navegável direto pelo GitHub.

---

## Mapa Mental

```mermaid
graph LR
    B((Brain))

    B --- R([Redes])
    B --- S([Seguranca])
    B --- L([Linux])
    B --- D([Dev])
    B --- M([Monitoramento])
    B --- H([Homelab])

    R --- R1(OLT Huawei)
    R --- R2(MikroTik)
    R --- R3(UniFi / Grandstream)
    R --- R4(VoIP / SIP)
    R --- R5(Wireshark)
    R --- R6(Troubleshooting CLI)

    S --- S1(OPNsense)
    S --- S2(Fortinet)
    S --- S3(Auditoria & Nmap)
    S --- S4(IBSEC)

    L --- L1(Administracao)
    L --- L2(Proxmox & Dell)
    L --- L3(Dominio AD)

    D --- D1(Git & GitHub)
    D --- D2(Web & Deploy)
    D --- D3(Backend & Banco)

    M --- M1(Zabbix & Grafana)
    M --- M2(Wanguard & NetFlow)

    H --- H1(Infra Base)
    H --- H2(Servicos & Midia)

    classDef core fill:#1f2937,stroke:#60a5fa,stroke-width:2px,color:#f9fafb;
    classDef area fill:#111827,stroke:#9ca3af,stroke-width:1px,color:#e5e7eb;
    classDef leaf fill:transparent,stroke:#4b5563,stroke-width:1px,color:#9ca3af;

    class B core;
    class R,S,L,D,M,H area;
    class R1,R2,R3,R4,R5,R6,S1,S2,S3,S4,L1,L2,L3,D1,D2,D3,M1,M2,H1,H2 leaf;
```

---

## Índice de Conteúdo

### Redes
* **OLT Huawei:**
  * [Sistema e Navegação](./Redes/OLT/sistema_e_navega_o_olt_huawei.txt) · [Busca de ONUs](./Redes/OLT/busca_de_onus_olt_huawei.txt) · [Sinal e Diagnóstico](./Redes/OLT/sinal_e_diagn_stico_olt_huawei.txt) · [Provisionamento](./Redes/OLT/provisionamento_olt_huawei.txt) · [VLAN, MAC e Tráfego](./Redes/OLT/vlan_mac_e_tr_fego_olt_huawei.txt) · [Manutenção de ONUs](./Redes/OLT/manuten_o_de_onus_olt_huawei.txt) · [Alarmes e Logs](./Redes/OLT/alarmes_e_logs_olt_huawei.txt)
* **MikroTik:**
  * [Básico e Menus](./Redes/MikroTik/basico_e_menus_do_routeros.md) · [Interfaces e Uplink](./Redes/MikroTik/interfaces_portas_e_uplink.md) · [Backup, E-mail e NTP](./Redes/MikroTik/sistema_backup_e_mail_e_horario_ntp.md) · [Diagnóstico](./Redes/MikroTik/diagnostico_e_troubleshooting_no_mikrotik.md) · [SFP e ONU Stick](./Redes/MikroTik/sfp_e_onu_stick_no_mikrotik.md) · [VPN L2TP/IPsec](./Redes/MikroTik/vpn_l2tp_ipsec_winbox_e_ubuntu.md) · [Firewall e Hardening](./Redes/MikroTik/firewall_e_hardening_basico.md)
* **UniFi & Grandstream:**
  * [Subir Controller UniFi](./Redes/UniFi/subir_a_unifi_controller.md) · [Redes, VLANs e Canais](./Redes/UniFi/redes_vlans_e_canais_no_unifi.md) · [Adoção e SSH UniFi](./Redes/UniFi/ado_o_ssh_e_troubleshooting_no_unifi.md) · [Controladoras Grandstream](./Redes/UniFi/controladoras_da_grandstream_gwn.md) · [Config e Troubleshooting Grandstream](./Redes/UniFi/configura_o_e_troubleshooting_grandstream.md)
* **VoIP / SIP:**
  * [Conceitos e Arquitetura](./Redes/VoIP-SIP/conceitos_e_arquitetura_voip_sip.md) · [Ramais, Troncos e Firewall](./Redes/VoIP-SIP/configuracao_de_ramais_troncos_e_firewall.md) · [Códigos SIP e Erros](./Redes/VoIP-SIP/codigos_sip_e_erros_comuns.md) · [Troubleshooting (sngrep/Asterisk/Wireshark)](./Redes/VoIP-SIP/troubleshooting_voip_sngrep_asterisk_e_wireshark.md)
* **Wireshark:**
  * [O que é e como funciona](./Redes/Wireshark/o_que_e_como_funciona_o_wireshark.md) · [Filtros Essenciais](./Redes/Wireshark/filtros_essenciais_do_wireshark.md) · [tcpdump para Wireshark](./Redes/Wireshark/capturando_com_tcpdump_para_o_wireshark.md) · [Diagnóstico na Prática](./Redes/Wireshark/diagnostico_na_pratica_com_wireshark.md)
* **Troubleshooting CLI:**
  * [Diagnóstico de Rede no Linux](./Redes/Troubleshooting-CLI/diagn_stico_de_rede_no_linux_cli.md)

---

### Segurança
* **OPNsense:**
  * [Conceitos e Interface](./Seguranca/OPNsense/opnsense_conceitos_e_interface.md) · [Isolamento VLAN IoT](./Seguranca/OPNsense/opnsense_isolamento_de_vlan_iot.md) · [NAT, Backup e Hardening](./Seguranca/OPNsense/opnsense_nat_backup_e_hardening.md)
* **Fortinet (FortiGate):**
  * [GUI e Arquitetura](./Seguranca/Fortinet/fortigate_gui_e_arquitetura.md) · [Políticas, NAT e Perfis](./Seguranca/Fortinet/fortigate_pol_ticas_nat_e_perfis.md) · [CLI e Diagnóstico](./Seguranca/Fortinet/fortigate_cli_e_diagn_stico.md)
* **Auditoria & Nmap:**
  * [Nmap na Prática](./Seguranca/Auditoria-e-Nmap/nmap_na_pr_tica.md) · [Investigação de Bloqueios e Blacklist](./Seguranca/Auditoria-e-Nmap/investiga_o_de_bloqueios_e_blacklist.md)
* **Fundamentos (IBSEC):**
  * [Hardening e Defesa](./Seguranca/Fundamentos-IBSEC/fundamentos_de_hardening_e_defesa_ibsec.md)

---

### Linux
* **Administração:**
  * [Comandos Úteis](./Linux/Administracao/comandos_uteis_do_linux.md) · [Systemd, Logs e Serviços](./Linux/Administracao/systemd_logs_e_servicos.md) · [Memória, ZRAM e OOMD](./Linux/Administracao/memoria_zram_e_oomd.md) · [Bash Scripts e Automação](./Linux/Administracao/bash_scripts_e_automacao.md) · [SSH, Chaves e Hardening](./Linux/Administracao/ssh_chaves_e_hardening.md) · [Docker e Compose](./Linux/Administracao/docker_e_docker_compose.md) · [Firewall UFW](./Linux/Administracao/firewall_ufw_no_ubuntu.md)
* **Proxmox & Servidores:**
  * [Proxmox Básico e Rede](./Linux/Proxmox-e-Servidores/proxmox_basico_e_rede.md) · [Dell PowerEdge e PERC H700](./Linux/Proxmox-e-Servidores/dell_poweredge_e_perc_h700.md) · [ipmitool e iDRAC](./Linux/Proxmox-e-Servidores/ipmitool_e_idrac.md)
* **Domínio AD:**
  * [Ubuntu no Active Directory](./Linux/Dominio-AD/ubuntu_no_active_directory.md)

---

### Dev
* **Git & GitHub:**
  * [Comandos Git do Dia a Dia](./Dev/Git-e-GitHub/comandos_git_do_dia_a_dia.md) · [SSH e Boas Práticas](./Dev/Git-e-GitHub/ssh_e_boas_praticas_no_repositorio.md)
* **Web & Deploy:**
  * [Vercel e Supabase (Segurança)](./Dev/Web-e-Depoly/vercel_e_supabase_seguranca.md) · [Nginx Proxy Reverso e SSL](./Dev/Web-e-Depoly/nginx_proxy_reverso_e_ssl.md) · [HTTP, APIs e Debug](./Dev/Web-e-Depoly/http_apis_e_debug.md)
* **Backend & Banco:**
  * [Python - Ambiente e APIs](./Dev/Backend-e-Banco/python_ambiente_e_apis.md) · [Node.js e Next.js Básico](./Dev/Backend-e-Banco/node_js_e_next_js_basico.md) · [PostgreSQL - Comandos Essenciais](./Dev/Backend-e-Banco/postgresql_comandos_essenciais.md)

---

### Monitoramento
* **Zabbix & Grafana:**
  * [Arquitetura e Instalação](./Monitoramento/Zabbix-e-Grafana/zabbix_e_grafana_arquitetura_e_instalacao.md) · [SNMP (OLT/MikroTik) e Agentes](./Monitoramento/Zabbix-e-Grafana/snmp_em_olt_mikrotik_e_agentes.md) · [Grafana - Dashboards e Alertas](./Monitoramento/Zabbix-e-Grafana/grafana_dashboards_e_alertas.md)
* **Fluxo & Anti-DDoS:**
  * [Wanguard - Arquitetura e Operação](./Monitoramento/Fluxo-e-Anti-DDoS/wanguard_arquitetura_e_operacao_anti_ddos.md) · [NetFlow e FastNetMon (Lab)](./Monitoramento/Fluxo-e-Anti-DDoS/netflow_e_fastnetmon_em_laboratorio.md)

---

### Homelab
* **Infra Base:**
  * [Pi-hole e Unbound DNS](./Homelab/Infra-Base/pi_hole_e_unbound_dns.md) · [Proxy Reverso NPM e SSL](./Homelab/Infra-Base/proxy_reverso_npm_e_ssl.md) · [Acesso Remoto (WireGuard/Tailscale)](./Homelab/Infra-Base/acesso_remoto_wireguard_e_tailscale.md) · [Dockge e Homepage](./Homelab/Infra-Base/dockge_portainer_e_homepage.md)
* **Serviços & Mídia:**
  * [Jellyfin Media Server](./Homelab/Servicos-e-Midia/jellyfin_media_server.md) · [Uptime Kuma e Vaultwarden](./Homelab/Servicos-e-Midia/uptime_kuma_e_vaultwarden.md) · [Immich e Rotina de Backup](./Homelab/Servicos-e-Midia/immich_e_rotina_de_backup.md)