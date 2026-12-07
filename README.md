# 🧠 Ginzu Brain

> *Segundo cérebro técnico: comandos rápidos de operação, topologias, labs de redes, cibersegurança e anotações de estudo.*

Estruturado em **Markdown compatível com Obsidian** para navegação por links bidirecionais (`[[nota]]`), busca rápida em troubleshooting e futura visualização em grafo web.

---

### 🕸️ Mapa Mental (Visão Geral)

```mermaid
graph TD
    BRAIN((🧠 GINZU BRAIN)) --> REDES[🌐 Redes]
    BRAIN --> SEC[🛡️ Cibersegurança]
    BRAIN --> INFRA[🖥️ Infra & Linux]
    BRAIN --> DEV[💻 Dev & Labs]

    REDES --> MK[MikroTik / RouterOS]
    REDES --> UNIFI[UniFi / Switching]
    REDES --> VOIP[VoIP / SIP]
    REDES --> TROUBLE[Wireshark & Nmap]

    SEC --> FORTI[Fortinet / FortiGate]
    SEC --> OPN[OPNsense]
    SEC --> IBSEC[Trilha IBSEC]

    INFRA --> LINUX[Ubuntu / Bash]
    INFRA --> PROX[Proxmox VE]

    DEV --> PY[Python]
    DEV --> JAVA[Java 40h]
    DEV --> WEB[Next.js / Supabase]
