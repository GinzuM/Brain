# Sistema: Backup, Disparo de E-mail e Horário (NTP)

Configurações essenciais para manter o MikroTik com a hora certa (fundamental para logs e VPN), backups em dia e alertas por e-mail.

---

## 1. Configurar Horário (Servidor NTP e Fuso Horário)

Se o relógio do MikroTik estiver errado, os logs não batem com a realidade e certificados/VPNs podem falhar.

**Pelo WinBox:**
1. **Fuso Horário:** Vá em **System → Clock** → em **Time Zone Name**, escolha `America/Sao_Paulo`.
2. **Servidor de Horário (NTP):** Vá em **System → SNTP Client** (na v7 é **System → NTP Client**).
   * Marque **Enabled**.
   * Em **Servers**, adicione os servidores oficiais do NTP.br: `a.st1.ntp.br` e `b.st1.ntp.br` (ou `pool.ntp.org`).
   * Clique em Apply e veja se o status muda para `synchronized`.

**Pelo Terminal (RouterOS v7):**
```routeros
/system clock set time-zone-name=America/Sao_Paulo
/system ntp client set enabled=yes
/system ntp client servers add address=a.st1.ntp.br
/system ntp client servers add address=b.st1.ntp.br
```

Conferir se sincronizou:
```routeros
/system ntp client print
/system clock print
```

---

## 2. Como fazer Backup (Os 2 tipos que existem)

No MikroTik existem dois formatos de backup e é importante saber a diferença:

* **`.backup` (Binário):** Salva TUDO (inclusive usuários, senhas e certificados), mas **só serve para restaurar no mesmo modelo exato de MikroTik**.
* **`.rsc` (Export em texto):** Gera um arquivo de texto com todos os comandos de configuração. Você consegue ler no bloco de notas e colar em qualquer outro modelo de MikroTik (não exporta senhas de usuários por segurança).

**Pelo WinBox:**
* Vá em **Files** → clique no botão **Backup** → dê um nome e clique em Backup. Depois é só arrastar o arquivo da janela do WinBox direto pra sua área de trabalho.

**Pelo Terminal:**
Gerar backup binário:
```routeros
/system backup save name=bkp-mikrotik
```

Gerar export em texto (`.rsc`) sem expor senhas:
```routeros
/export file=config-mikrotik
```

---

## 3. Configurar Disparo de E-mail

Serve para o MikroTik te mandar um e-mail automático quando um link cair (via Netwatch) ou enviar o backup todo dia.

*(Dica: se usar Gmail, precisa ativar a verificação em 2 etapas na conta Google e gerar uma **Senha de App** específica; a senha normal do Gmail não funciona no SMTP).*

**Pelo WinBox:**
1. Vá em **Tools → Email**.
2. **Server:** `smtp.gmail.com` (ou o SMTP do seu provedor).
3. **Port:** `587`
4. **Start TLS:** `yes` (na v7: *TLS: starttls*).
5. **From:** `seu-email@gmail.com`
6. **User:** `seu-email@gmail.com`
7. **Password:** Sua Senha de App.

**Pelo Terminal (RouterOS v7):**
```routeros
/tool e-mail set server=smtp.gmail.com port=587 tls=starttls from="seu-email@gmail.com" user="seu-email@gmail.com" password="SUA-SENHA-DE-APP"
```

Testar o disparo de e-mail:
```routeros
/tool e-mail send to="destino@dominio.com" subject="Teste MikroTik" body="Disparo de email funcionando!"
```

Enviar o backup `.rsc` anexado por e-mail:
```routeros
/export file=bkp-diario
/tool e-mail send to="destino@dominio.com" subject="Backup Diario MikroTik" body="Segue configuracao em anexo." file=bkp-diario.rsc
```