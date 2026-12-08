# Dell PowerEdge e Controladora PERC H700

Cuidados práticos ao subir Proxmox (ou Linux) em servidores Dell PowerEdge com controladora RAID **PERC H700**.

---

## 1. Por que NÃO usar ZFS com a PERC H700

* A **PERC H700** é uma controladora **RAID de hardware puro** — ela **não** tem modo HBA / IT Mode (não passa os discos crus direto pro sistema operacional).
* O **ZFS** precisa enxergar os discos físicos diretamente para gerenciar cache, integridade de blocos e dados SMART. Colocar ZFS em cima de um RAID de hardware pode causar degradação de performance e risco de corrupção silenciosa.
* **O jeito certo com a H700:**
  1. Crie o arranjo RAID (ex: RAID 1, RAID 5 ou RAID 10) direto na BIOS da PERC H700 (`Ctrl + R` no boot).
  2. Na instalação do Proxmox, use **`ext4` / `LVM-Thin`** em cima do disco virtual entregue pela controladora.

---

## 2. Atualização de Firmware (BIOS e PERC)

Antes de colocar um PowerEdge antigo em produção, sempre atualize a BIOS, o firmware da PERC H700 e o iDRAC. Firmware velho costuma dar erro bobo de detecção de disco, ventoinha no talo ou falha de boot.

* **Via Modo Debug / Live Linux:** Quando o Lifecycle Controller estiver muito antigo e não baixar via rede, dá para subir um ambiente Linux (ou o modo Debug do instalador do Proxmox), carregar o binário `.BIN` oficial da Dell para Linux e executar direto pelo terminal com permissão de execução (`chmod +x arquivo.BIN && ./arquivo.BIN`).
* **Atenção:** Nunca desligue ou reinicie o servidor no meio de uma atualização de firmware da controladora.

---

## Conexões
* Configuração do sistema em cima do servidor: [Proxmox Básico e Rede](./proxmox-basico-e-rede.md)
* Forçar boot na BIOS remotamente: [ipmitool e iDRAC](./ipmitool-e-idrac.md)