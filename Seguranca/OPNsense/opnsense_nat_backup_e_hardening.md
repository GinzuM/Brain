# OPNsense - NAT, Backup e Hardening

Checklist básico de proteção do próprio firewall, redirecionamento de portas e como nunca perder a configuração.

---

## 1. Hardening Básico (Protegendo o OPNsense)

* **Nunca exponha a interface Web ou SSH na WAN:** Por padrão o OPNsense já bloqueia tudo na WAN. Nunca crie regra liberando a porta `443` ou `22` para o mundo inteiro; se precisar gerenciar de fora, feche uma **VPN** (WireGuard ou OpenVPN) e acesse pelo IP interno.
* **Restringir a interface de escuta da WebGUI:** Vá em **System → Settings → Administration → Listen Interfaces** e selecione apenas a sua `LAN` (ou VLAN de gerência).
* **Desativar SSH se não usa:** Deixe o SSH desabilitado em *System → Settings → Administration*, ou habilite apenas com autenticação por chave pública (sem senha).
* **Bloquear redes privadas na WAN:** Em **Interfaces → WAN**, deixe marcado **Block private networks** e **Block bogon networks** (só desmarque *Block private* se o OPNsense estiver atrás de um modem roteado entregando IP `192.168.x.x` na WAN).

---

## 2. Redirecionamento de Porta (Port Forward)

Quando precisa publicar um serviço interno (ex: servidor web ou VPN):
1. Vá em **Firewall → NAT → Port Forward → `+`**.
2. **Interface:** `WAN`
3. **Protocol:** `TCP` (ou `UDP`)
4. **Destination:** `WAN address`
5. **Destination port range:** porta externa (ex: `443`).
6. **Redirect target IP:** IP do servidor interno (ex: `192.168.10.20`).
7. **Redirect target port:** porta interna do serviço.
8. Em **Filter rule association**, deixe `Add associated filter rule` para ele já criar a regra na aba WAN automaticamente.

---

## 3. Backup da Configuração (XML)

O OPNsense salva absolutamente toda a configuração dele em um único arquivo `.xml` bem leve.

* **Backup manual:** Vá em **System → Configuration → Backups** e clique em **Download configuration**.
* **Antes de atualizar ou mexer em regra crítica:** Sempre baixe o XML. Se algo der errado, você sobe um OPNsense zerado, importa o XML e tudo volta igual em 2 minutos.
* **Histórico local:** Em **System → Configuration → History**, você consegue ver o *diff* (o que mudou) e reverter para qualquer alteração anterior com um clique.

---

## Conexões
* Voltar ao básico: [Conceitos e Interface](./conceitos-e-interface.md)
* Conceitos gerais de defesa: [Hardening e Defesa](../Fundamentos-IBSEC/hardening-e-defesa.md)