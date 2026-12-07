---
titulo: "OLT Huawei — Diagnóstico de ONUs (GPON)"
area: "redes"
tags: [huawei, olt, onu, gpon, fibra, redes]
---

# OLT Huawei — Diagnóstico de ONUs (GPON)

## Acesso aos Modos de Privilégio
```text
enable
config
```

## Descoberta e Status Geral
```text
# Listar ONUs aguardando provisionamento
display ont autofind all

# Entrar na placa GPON (ex: frame 0 / slot 1) e listar resumo da porta 0
interface gpon 0/1
display ont info summary 0

# Detalhes completos de uma ONU específica
display ont info 0 <ONT-ID>
```

## Leitura Óptica e Firmware
```text
# Potência Rx/Tx, temperatura e tensão da ONU
display ont optical-info <PORT> <ONT-ID>

# Modelo e versão de firmware da ONU
display ont version <PORT> <ONT-ID>
```

## Referência Rápida de Sinal Óptico (GPON)
| Faixa (Rx) | Estado | Ação Recomendada |
| :--- | :--- | :--- |
| **`-15 dBm` a `-24 dBm`** | Ideal | Operação normal |
| **`-25 dBm` a `-27 dBm`** | Atenção | Checar conector, emenda/fusão ou curvatura |
| **Abaixo de `-28 dBm`** | Crítico | Alto risco de perda de pacotes ou queda |

## Notas Relacionadas
* [[mikrotik-sfp-e-onu-stick]]
