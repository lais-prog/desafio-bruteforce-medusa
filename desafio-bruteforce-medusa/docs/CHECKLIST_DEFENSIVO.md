# Checklist Defensivo: Prevenção, Detecção e Resposta a Força Bruta

Use este checklist para validar a postura de segurança dos serviços **FTP**, **Web (HTTP/HTTPS)** e **SMB** após qualquer auditoria em ambiente autorizado.

## 1. Prevenção (Hardening)

- [ ] Alterar todas as credenciais padrão de instalação e desativar contas sem uso.
- [ ] Aplicar política de senhas fortes (12–16+ caracteres) com verificação contra senhas vazadas.
- [ ] Habilitar **MFA / 2FA** em painéis administrativos, VPNs e serviços expostos.
- [ ] Substituir **FTP** por **SFTP** (SSH com chave) ou exigir FTPS com TLS 1.2+ (`configs/vsftpd-hardening.conf`).
- [ ] Desativar **SMBv1** e exigir **SMBv3** com assinatura obrigatória (`configs/smb-hardening.conf`).
- [ ] Restringir acesso às portas `21` e `445` por firewall e VLANs de gerência (nunca expor diretamente à Internet).
- [ ] Configurar *rate limiting* e CAPTCHA em endpoints de login Web (`configs/nginx-rate-limit.conf`).
- [ ] Habilitar **Fail2ban** ou bloqueio equivalente no firewall/WAF (`configs/fail2ban-jail.local`).

## 2. Detecção (Logs e SIEM)

- [ ] Encaminhar logs de autenticação (`vsftpd.log`, logs de acesso/erro HTTP, logs Samba e `auth.log`) para um **SIEM** (ex.: Wazuh, ELK).
- [ ] Criar alerta para picos de falha de autenticação vindos do mesmo IP (ex.: >= 10 tentativas em 5 minutos).
- [ ] Monitorar sequências de respostas HTTP `401` / `403` ou múltiplos `POST`/`GET` em rotas `/login` e `/admin`.
- [ ] Alertar sobre sucesso de login imediatamente precedido por rajada de falhas (padrão clássico de *credential stuffing* / força bruta bem-sucedida).
- [ ] Registrar e revisar regularmente IPs bloqueados pelo Fail2ban / WAF para identificar origens reincidentes.

## 3. Resposta a Incidentes

- [ ] Bloquear temporária ou permanentemente o IP/bloco atacante no firewall de borda ou WAF.
- [ ] Revogar sessões ativas e rotacionar imediatamente a credencial caso haja suspeita de comprometimento.
- [ ] Auditar ações executadas pela conta afetada (arquivos acessados, alterados ou exfiltrados) na janela do incidente.
- [ ] Preservar evidências (logs brutos com carimbo de data/hora sincronizado via NTP).
- [ ] Documentar causa raiz, impacto e medidas corretivas para evitar recorrência.
