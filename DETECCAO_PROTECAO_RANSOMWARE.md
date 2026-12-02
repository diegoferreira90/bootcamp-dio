# 🛡️ Guia Técnico de Detecção e Proteção contra Ransomware

Este documento apresenta medidas preventivas, indicadores de detecção e procedimentos de resposta a incidentes para proteger ambientes contra ataques de **ransomware**.

---

## 1. Proteção e Prevenção

### 🔒 Backups Seguros (Regra 3-2-1-1-0)
- Mantenha **3 cópias** dos dados em **2 mídias diferentes**, sendo **1 fora do local** (*offsite*) e **1 imutável/offline** (*air-gapped*), com **0 erros** verificados em testes de restauração.
- Proteja credenciais e painéis de backup com **MFA** e contas separadas do domínio principal.

### 🔒 Controle de Acesso e Segmentação
- **Princípio do menor privilégio:** remova permissões administrativas desnecessárias e restrinja compartilhamentos de rede (SMB).
- **Segmentação de rede:** isole servidores críticos, backups e estações de trabalho para conter movimentação lateral.
- **Autenticação Multifator (MFA):** obrigatória em VPNs, RDP, e-mail e acessos administrativos.
- **Desativar/restringir RDP exposto:** nunca exponha a porta `3389` diretamente à internet.

### 🔒 Endurecimento de Sistema (Hardening)
- **Atualizações:** aplique patches críticos rapidamente, especialmente em VPNs, firewalls e serviços expostos.
- **Bloqueio de execução:** restrinja macros do Office, scripts (`PowerShell`, `WScript`, `HTA`) e utilize *Controlled Folder Access* (Windows Defender) ou AppLocker.
- **EDR/Antimalware:** mantenha proteção comportamental ativa para interromper criptografia em massa.

---

## 2. Detecção de Ransomware

### 🔍 Indicadores Comportamentais no Host
- **Criptografia / Renomeação em massa:** grande volume de operações de leitura, escrita, renomeação (adição de extensões desconhecidas) e exclusão em segundos.
- **Alta entropia nos arquivos:** arquivos recém-modificados passam a apresentar entropia próxima ao máximo (característico de dados criptografados).
- **Destruição de cópias de sombra e backups locais:** execução de comandos para impedir recuperação, como:
  - `vssadmin delete shadows /all /quiet`
  - `wmic shadowcopy delete`
  - `bcdedit /set {default} recoveryenabled No`
  - `wbadmin delete catalog -quiet`
- **Criação de notas de resgate:** surgimento repentino de arquivos como `README.txt`, `DECRYPT_FILES.html` em múltiplos diretórios.

### 🔍 Telemetria e Logs Relevantes
- **Windows Event Logs / Sysmon:**
  - `4688` / **Sysmon ID 1:** execução suspeita de `vssadmin.exe`, `wmic.exe`, `bcdedit.exe`, `powershell.exe` com parâmetros ofuscados.
  - **Sysmon ID 11 / 23:** criação/exclusão em massa de arquivos em curto intervalo.
  - `4624` / `4625` / `4768`: tentativas de movimentação lateral ou força bruta em contas privilegiadas.
- **Linux:**
  - Monitoramento via `auditd` de alterações em massa em diretórios críticos (`/var/www`, `/home`, `/srv`) e paradas abruptas de serviços de banco de dados.

### 🔍 Indicadores de Rede
- Varredura interna de portas (`445/SMB`, `3389/RDP`, `22/SSH`) indicando movimentação lateral.
- Tráfego anômalo de exfiltração antes da criptografia (*double extortion*) para serviços em nuvem não autorizados ou IPs externos.

---

## 3. Resposta a Incidentes

1. **Isolar imediatamente:** desconecte as máquinas afetadas da rede (cabo/Wi-Fi), sem desligá-las abruptamente caso seja necessária análise de memória.
2. **Conter a propagação:** desative contas comprometidas, bloqueie IPs/domínios maliciosos no firewall e isole compartilhamentos SMB.
3. **Preservar evidências:** colete logs (`Security`, `Sysmon`, firewall) e identifique o vetor inicial de entrada.
4. **Não pagar o resgate:** o pagamento não garante a recuperação dos dados e financia atividades criminosas.
5. **Erradicar e recuperar:** reconstrua os sistemas afetados a partir de imagens limpas e restaure os dados usando backups offline/imutáveis verificados.

---

## 4. Referências Técnicas Validadas

- **MITRE ATT&CK – Data Encrypted for Impact:** [T1486](https://attack.mitre.org/techniques/T1486/)
- **MITRE ATT&CK – Inhibit System Recovery:** [T1490](https://attack.mitre.org/techniques/T1490/)
- **CISA – StopRansomware Guide:** [cisa.gov/stopransomware](https://www.cisa.gov/stopransomware)
- **NIST SP 800-83 / Cybersecurity Framework:** [csrc.nist.gov](https://csrc.nist.gov/publications/detail/sp/800-83/rev-1/final)
