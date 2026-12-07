# Alarmes e Logs (OLT Huawei)

Lista todos os alarmes ativos no momento na OLT (placas fora, portas em LOS, temperatura, fonte, etc.):
```text
display alarm active all
```

Lista apenas os alarmes ativos de uma porta GPON específica:
```text
display alarm active port 0/<SLOT>/<PORTA>
```

Mostra o histórico de alarmes recentes que ocorreram e já normalizaram:
```text
display alarm history all list
```

Mostra o histórico de eventos (mudanças de estado, quedas e reconexões) da OLT:
```text
display event history all list
```

Exibe o buffer de logs recentes da OLT (comandos executados, eventos de sistema e erros):
```text
display logbuffer
```

> Diferença rápida nos motivos de queda mais comuns:
> - `dying-gasp`: Falta de energia elétrica na ONU (cliente desligou ou caiu a luz).
> - `LOSi` / `LOBi` / `LOFi`: Perda de sinal óptico (fibra rompida, conector solto ou atenuação extrema).
