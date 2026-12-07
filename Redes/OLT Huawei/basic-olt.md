# Sistema e Navegação (OLT Huawei)

Entra no modo privilegiado da OLT (libera comandos de diagnóstico e acesso ao config):
```text
enable
```

Entra no modo de configuração global (necessário para entrar nas placas GPON e rodar displays específicos):
```text
config
```

Volta um nível na hierarquia de menus (ex: sai da interface GPON e volta pro `config`):
```text
quit
```

Sai direto de qualquer subnível e volta para o modo privilegiado (`enable`):
```text
return
```

Controla ou desativa a paginação (`---- More ----`) para listar saídas longas sem ficar apertando espaço:
```text
scroll
```

Desativa o modo interativo de confirmação/paginação (útil para scripts ou consultas longas):
```text
undo smart
```

Mostra todas as placas instaladas no chassi (frame 0), modelo e status (Normal, Offline, Failed):
```text
display board 0
```

Mostra o uso de CPU da placa no slot especificado:
```text
display cpu 0/<SLOT>
```

Mostra o uso de memória RAM da placa no slot especificado:
```text
display memory 0/<SLOT>
```

Exibe a temperatura atual das placas do chassi:
```text
display temperature 0
```

Mostra a versão de firmware/software da OLT e o tempo ligada (uptime):
```text
display version
```

Lista os usuários conectados atualmente na CLI da OLT:
```text
display terminal user all
```

Salva a configuração da memória RAM na flash (obrigatório para não perder alterações se a OLT reiniciar):
```text
save
```
