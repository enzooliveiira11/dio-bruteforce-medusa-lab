# 🔐 Laboratório Prático: Ataques de Força Bruta com Medusa e Kali Linux

Projeto desenvolvido para o desafio prático de Cibersegurança da **DIO**, simulando reconhecimento, enumeração de serviços e testes controlados de força bruta e *password spraying* em ambiente isolado.

> **Aviso Legal e Ético:** Todos os testes documentados neste repositório foram executados exclusivamente em laboratório local isolado (rede *Host-Only*), com máquinas virtuais próprias e propositalmente vulneráveis (**Metasploitable 2** e **DVWA**). Nunca execute essas técnicas contra sistemas sem autorização expressa.

---

## 🎯 Objetivos do Laboratório

* Configurar um ambiente controlado de auditoria com **Kali Linux** e **Metasploitable 2** no Oracle VirtualBox.
* Realizar reconhecimento de rede e identificação de serviços com **Nmap**.
* Simular ataques de autenticação com **Medusa** em três cenários distintos:
  1. **FTP** (força bruta tradicional);
  2. **Aplicação Web / DVWA** (formulário HTML);
  3. **SMB / Samba** (*password spraying* após enumeração com `enum4linux`).
* Validar os acessos obtidos manualmente e propor medidas práticas de mitigação.

---

## 🛠️ Ambiente e Ferramentas

| Categoria | Ferramenta / Recurso | Função no Laboratório |
| :--- | :--- | :--- |
| **Virtualização** | Oracle VirtualBox | Execução das VMs em rede interna (*Host-Only*) |
| **Máquina Atacante** | Kali Linux | Execução das ferramentas de reconhecimento e auditoria |
| **Máquina Alvo** | Metasploitable 2 (`192.168.56.101`) | Ambiente vulnerável com FTP, SSH, HTTP (DVWA) e SMB |
| **Rede e Recon** | `ip a`, `ping`, `nmap` | Descoberta de IP, conectividade e varredura de portas/versões |
| **Enumeração SMB** | `enum4linux`, `tee`, `less` | Coleta de grupo de trabalho/usuários e análise de saída |
| **Wordlists** | `echo -e` | Criação de listas simples de usuários e senhas |
| **Auditoria de Senhas** | `medusa` | Testes de força bruta e *password spraying* |
| **Validação** | `ftp`, `smbclient` | Confirmação manual de credenciais e listagem de compartilhamentos |

---

## 📂 Estrutura do Repositório

```text
dio-bruteforce-medusa-lab/
├── README.md                    # Documentação principal do laboratório
├── wordlists/                   # Listas simples utilizadas nos testes
│   ├── users.txt
│   ├── password.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
├── outputs/                     # Evidências em texto geradas no terminal
│   └── enum4_output.txt
└── images/                      # Capturas de tela em ordem cronológica
    ├── 01-nmap-scan.png
    ├── 02-medusa-ftp.png
    ├── 03-medusa-dvwa.png
    ├── 04-enum4linux-smb.png
    ├── 05-medusa-smb-spray.png
    └── 06-smbclient-list.png
```

---

## 🚀 Passo a Passo Executado

### 1. Conectividade e Reconhecimento (Nmap)

Após confirmar o endereço IP da VM alvo (`ip a`) e validar a comunicação na rede interna:

```bash
ping -c 3 192.168.56.101
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

* **O que foi identificado:**
  * `21/tcp` — `ftp` (`vsftpd 2.3.4`)
  * `22/tcp` — `ssh` (`OpenSSH 4.7p1`)
  * `80/tcp` — `http` (`Apache httpd 2.2.8`)
  * `139/tcp` e `445/tcp` — `netbios-ssn` (`Samba smbd 3.X - 4.X`)

![Varredura Nmap](images/01-nmap-scan.png)

---

### 2. Criação das Wordlists

Foram geradas listas curtas de estudo utilizando `echo -e` (para interpretar `\n` como quebra de linha) e redirecionamento de saída (`>`):

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > wordlists/users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > wordlists/password.txt
echo -e "user\nmsfadmin\nservice" > wordlists/smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > wordlists/senhas_spray.txt
```

---

### 3. Força Bruta em FTP com Medusa

Execução do Medusa contra o serviço FTP na porta `21/tcp`, utilizando listas de usuários (`-U`), senhas (`-P`), módulo `ftp` (`-M`) e 6 threads simultâneas (`-t 6`):

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/password.txt -M ftp -t 6
```

* **Resultado:** Credencial válida identificada: `msfadmin` / `msfadmin` (`[SUCCESS]`).
* **Validação manual:** Acesso confirmado via `ftp 192.168.56.101`, utilizando comandos internos como `ls` (listar arquivos), `get` (baixar arquivos) e `help` (consultar comandos disponíveis).

![Força Bruta FTP com Medusa](images/02-medusa-ftp.png)

---

### 4. Teste em Formulário Web (DVWA): Diagnóstico e Solução

A automação contra o formulário de login do DVWA (`/dvwa/login.php`) passou por três etapas de diagnóstico até a validação real da credencial:

1. **Tentativa com `medusa -M http` (falso positivo):** O módulo `http` é voltado para autenticação HTTP básica e não aceita parâmetros de formulário (`PAGE`, `FORM`, `FAIL`), exibindo `WARNING: Invalid method` e marcando todas as combinações como `[SUCCESS]`.
2. **Correção para `medusa -M web-form` (`error code 302`):** Eliminou os avisos de método inválido, mas esbarrou em `error code 302`, pois o módulo não segue redirecionamentos.
3. **Diagnóstico com `curl -i`:** A inspeção da resposta crua confirmou que o DVWA retorna um redirecionamento sem corpo HTML (`Content-Length: 0`):
   ```bash
   curl -i -s -X POST -d "username=admin&password=errada&Login=Login" [http://192.168.56.101/dvwa/login.php](http://192.168.56.101/dvwa/login.php) | head -n 15
   ```
   Saída principal: `HTTP/1.1 302 Found`, `Set-Cookie: security=high`, `Location: login.php` e `Content-Length: 0`.
4. **Execução final com `hydra`:** Como o Hydra permite validar falhas pelo cabeçalho de redirecionamento (`F=login.php`), o teste foi concluído com sucesso:
   ```bash
   hydra -L wordlists/users.txt -P wordlists/password.txt 192.168.56.101 http-post-form \
   "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=login.php"
   ```

* **Resultado:** `1 valid password found` — **`login: admin` / `password: password`**.

![Força Bruta DVWA com Hydra](images/03-medusa-dvwa.png)

---

### 5. Enumeração SMB com `enum4linux`

Coleta de informações do serviço Samba/SMB utilizando `enum4linux -a` com o operador *pipe* (`|`) e `tee` para exibir o resultado na tela e salvar simultaneamente em `outputs/enum4_output.txt`:

```bash
enum4linux -a 192.168.56.101 | tee outputs/enum4_output.txt
less outputs/enum4_output.txt
```

> *Nota:* O aviso `"may be a binary file"` exibido pelo `less` ocorre devido aos códigos de cor/caracteres especiais gerados pela ferramenta no arquivo de saída.

![Enumeração SMB com enum4linux](images/04-enum4linux-smb.png)

---

### 6. Password Spraying em SMB com Medusa

Teste de poucas senhas comuns contra múltiplos usuários (técnica de *password spraying*), reduzindo o paralelismo de login com `-t 2`:

```bash
medusa -h 192.168.56.101 -U wordlists/smb_users.txt -P wordlists/senhas_spray.txt -M smbnt -t 2
```

![Password Spraying SMB com Medusa](images/05-medusa-smb-spray.png)

---

### 7. Validação e Listagem de Compartilhamentos SMB

Com a credencial validada, o utilitário `smbclient` com a flag `-L` lista os recursos compartilhados disponíveis no alvo:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

![Listagem SMB com smbclient](images/06-smbclient-list.png)

---

## 🛡️ Medidas de Mitigação Recomendadas

| Serviço | Risco Explorado | Medidas de Prevenção |
| :--- | :--- | :--- |
| **Geral (Todos)** | Senhas fracas/padrão e ausência de limite de tentativas | Política de senhas fortes, bloqueio temporário de conta (*account lockout*), monitoramento de logs e autenticação multifator (MFA). |
| **FTP (`21/tcp`)** | Credenciais em texto puro e força bruta | Desativar FTP e migrar para **SFTP** ou **FTPS**; restringir acesso por firewall/VPN; aplicar `fail2ban` para bloquear IPs após falhas repetidas. |
| **Web / DVWA (`80/tcp`)** | Automação de tentativas no formulário de login | Implementar *rate limiting*, CAPTCHA após falhas consecutivas, *Web Application Firewall (WAF)*, HTTPS e mensagens de erro genéricas. |
| **SMB (`139`/`445`)** | Enumeração anônima e *password spraying* | Desabilitar sessões nulas (*null sessions*), remover compartilhamentos desnecessários, exigir princípio do menor privilégio e bloquear portas SMB na internet pública. |

---

## 📚 Aprendizados

* Diferenciação clara entre varredura de rede/serviços (**Nmap**), enumeração de ambiente (**enum4linux**) e testes de autenticação (**Medusa**).
* Compreensão prática das flags do Medusa (`-h`, `-U`/`-u`, `-P`/`-p`, `-M`, `-m`, `-t`/`-T`) e da importância de evitar falsos positivos em formulários HTML.
* Uso produtivo do terminal Linux com redirecionamentos (`>`, `| tee`) e validação manual de achados (`ftp`, `smbclient`).
* Importância de combinar visão ofensiva com recomendações concretas de defesa e documentação clara no GitHub.