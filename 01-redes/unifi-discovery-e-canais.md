# UniFi - Achar AP offline e ajustar Wi-Fi

Quando um AP some da controladora, confere primeiro na rede local antes de sair resetando:

```bash
# checar vizinhos LLDP
lldpcli show neighbors

# varrer ARP filtrando Ubiquiti
sudo arp-scan --localnet | grep -iE "ubiquiti|ui"
```

Se conseguir entrar no AP via SSH, vê o status e reaponta a controladora:

```bash
info
set-inform http://<ip-controladora>:8080/inform
```

Ajuste básico de canais pra parar de dar interferência:
- 2.4 GHz: só canal 1, 6 ou 11, largura travada em 20 MHz. Tira a potência do `Auto` (que costuma cravar no talo) e joga em `Low` ou `Medium`.
- 5 GHz: 40 MHz se tiver muito AP perto, 80 MHz se o espectro estiver limpo, sempre alternando canais entre APs vizinhos.

Ver também: [[opnsense-isolamento-vlan-iot]]
#redes #unifi #wifi
