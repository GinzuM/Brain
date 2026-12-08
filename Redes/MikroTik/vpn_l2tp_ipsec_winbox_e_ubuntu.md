# VPN L2TP/IPsec (WinBox e Cliente Ubuntu)

Como subir um servidor L2TP/IPsec no MikroTik pela interface gráfica e como evitar a dor de cabeça clássica de cifras incompatíveis ao conectar pelo Ubuntu.

---

## 1. Subir o Servidor L2TP/IPsec pelo WinBox (Passo a Passo)

1. **Criar um Pool de IPs para a VPN:**
   * Vá em **IP → Pool → `+`** → Name: `pool-vpn` → Addresses: `10.10.10.2-10.10.10.50`.
2. **Criar um Profile PPP:**
   * Vá em **PPP → aba Profiles → `+`** → Name: `profile-vpn`.
   * *Local Address:* `10.10.10.1`
   * *Remote Address:* `pool-vpn`
   * *DNS Server:* `1.1.1.1`
3. **Ativar o Servidor L2TP:**
   * Vá em **PPP → aba Interface** → clique no botão **L2TP Server**.
   * Marque **Enabled**.
   * *Default Profile:* `profile-vpn`.
   * *Use IPsec:* `required` (ou `yes`) e defina a **IPsec Secret** (chave pré-compartilhada forte).
   * *Authentication:* deixe marcado apenas `mschap2`.
4. **Criar os Usuários da VPN:**
   * Vá em **PPP → aba Secrets → `+`**.
   * Preencha *Name*, *Password*, *Service:* `l2tp` e *Profile:* `profile-vpn`.
5. **Liberar no Firewall (Input):**
   * Em **IP → Firewall → Filter Rules**, libere na chain `input` (acima do Drop final):
     * UDP portas `500`, `1701`, `4500`
     * Protocolo `ipsec-esp` (protocolo 50)

---

## 2. Alinhamento de Cifras (Ubuntu <-> MikroTik)

Quando o Ubuntu (`network-manager-l2tp` / strongSwan) recusa a conexão com erro de autenticação/timeout, quase sempre é divergência de algoritmo na Fase 1 (IKE) ou Fase 2 (ESP).

* **Evite algoritmos legados** (`3DES`, `MD5`, `DH Group 2`).
* Alinhe ambos os lados explicitamente (no MikroTik em **IP → IPsec → Profiles / Proposals** e no Ubuntu nas opções avançadas de IPsec):
  * **Phase 1 (IKE):** `aes256-sha256-modp2048`
  * **Phase 2 (ESP):** `aes256-sha256`

---

## 3. Debug em Tempo Real

Para ver exatamente em qual fase a VPN está barrando:

No **MikroTik**:
```routeros
/log print follow where topics~"ipsec|l2tp"
```

No **Ubuntu** (cliente):
```bash
journalctl -u NetworkManager -f
```