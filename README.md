# 🔐 Auditoria de Segurança com Kali Linux, Medusa e DVWA

![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Linux](https://img.shields.io/badge/OS-Kali%20Linux-blue)
![Security](https://img.shields.io/badge/Área-Cibersegurança-red)
![Ambiente](https://img.shields.io/badge/Ambiente-Controlado-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

> 🎓 **Instituição:** [DIO — Digital Innovation One](https://www.dio.me/)  
> **Formação:** Bootcamp Santander Cibersegurança do Zero à Prática  
> **Projeto:** Desafio prático de auditoria de segurança com Kali Linux, Medusa e DVWA

## 📌 Sobre o projeto

Este projeto documenta a implementação de uma auditoria prática de segurança em um ambiente virtual controlado, com foco na análise de vulnerabilidades relacionadas à autenticação, exposição de serviços e utilização de credenciais fracas.

O laboratório foi desenvolvido utilizando **Kali Linux, Metasploitable 2 e Damn Vulnerable Web Application (DVWA)**, com ferramentas como Medusa, Hydra, Nmap e Enum4linux.

Durante o desenvolvimento, foram realizados testes simulados envolvendo:

- Força bruta em serviços FTP.
- Testes automatizados de autenticação em formulários web utilizando DVWA.
- Enumeração de usuários e Password Spraying em serviços SMB.
- Validação manual das credenciais identificadas.
- Análise de falsos positivos apresentados por ferramentas automatizadas.
- Proposição de medidas de mitigação.

Todas as atividades foram realizadas exclusivamente em máquinas virtuais conectadas por uma rede isolada (Host-Only), com finalidade educacional.

## 🎯 Objetivos

- [x] Configurar um laboratório virtual para auditoria de segurança.
- [x] Validar a comunicação entre as máquinas virtuais.
- [x] Criar e organizar wordlists para os testes.
- [x] Identificar serviços expostos utilizando Nmap.
- [x] Realizar testes de autenticação no serviço FTP.
- [x] Avaliar mecanismos de autenticação web utilizando DVWA.
- [x] Comparar os resultados obtidos com Medusa e Hydra.
- [x] Identificar e analisar falsos positivos.
- [x] Realizar enumeração de usuários em serviços SMB.
- [x] Executar testes de Password Spraying.
- [x] Validar manualmente os acessos identificados.
- [x] Documentar evidências e propor medidas de mitigação.

## 🛠️ Tecnologias e ferramentas

### Ferramentas de auditoria

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional utilizado para auditoria |
| Metasploitable 2 | Máquina virtual intencionalmente vulnerável |
| DVWA | Aplicação web vulnerável para estudos |
| Nmap | Reconhecimento de portas e identificação de serviços |
| Medusa | Testes automatizados de autenticação |
| Hydra | Testes de autenticação em serviços e aplicações web |
| Enum4linux | Enumeração de informações SMB |
| SMBClient | Validação de acesso e compartilhamentos SMB |
| FTP Client | Validação manual de autenticação FTP |

### Ferramentas de apoio

| Ferramenta | Finalidade |
|---|---|
| VirtualBox | Virtualização do laboratório |
| Git | Controle de versão |
| GitHub | Hospedagem e documentação do projeto |

## 🖥️ Arquitetura do laboratório

O laboratório foi configurado no VirtualBox com duas máquinas virtuais conectadas por uma rede isolada do tipo **Host-Only**, permitindo a realização dos testes de segurança em um ambiente controlado.

**Nota de segurança:** Os endereços IP `192.168.56.x` pertencem à sub-rede utilizada pelo adaptador Host-Only do VirtualBox. Foram mantidos na documentação para facilitar a reprodução e a compreensão da configuração do ambiente.

### Configuração das máquinas

| Máquina | Endereço IP |
|---|---|
| Kali Linux | `192.168.56.103` |
| Metasploitable 2 | `192.168.56.102` |

**Diagrama da infraestrutura:**

```text
              LABORATÓRIO ISOLADO
                       |
                 Rede Host-Only
                       |
              +--------+--------+
              |                 |
          Kali Linux       Metasploitable 2
        192.168.56.103      192.168.56.102
              |                 |
        Ferramentas de    +-----+-----+
          Auditoria       |     |     |
                         FTP   HTTP   SMB
                          21    80    445
                                |
                               DVWA
```

### Preparação do ambiente e wordlists

Para garantir a comunicação e o isolamento do laboratório, validei a configuração de rede utilizando os comandos `ifconfig` e `ping`.

Os testes confirmaram a comunicação bidirecional entre Kali Linux e Metasploitable 2, com 0% de perda de pacotes na interface Host-Only.

As wordlists utilizadas nos testes foram criadas manualmente para simular cenários comuns de ambientes reais, com foco em usuários padrão e senhas fracas.

**Criação das wordlists de usuários e senhas (FTP/DVWA):**

```bash
# Criando lista de usuários
echo -e "admin\nmsfadmin\nroot\nftp" >  wordlists/user.txt

# Criando lista de senhas fracas
echo -e "12345\nmsfadmin\nadmin\nroot\nqwerty\npassword" > wordlists/pass.txt
```

**Evidências:**

- `images/ambiente/01_kali_ip.png`
- `images/ambiente/02_metasploitable_ip.png`
- `images/ambiente/03_ping_host_only_do_Kali_para_Metasploitable2.png`
- `images/ambiente/04_ping_host_only_do_Metasploitable2_para_Kali.png`
- `images/ambiente/05_wordlists_criadas.png`
- `images/ambiente/06_wordlists_visualizadas.png`

## 📁 Estrutura do projeto

```text
auditoria-seguranca-kali-medusa/
│
├── README.md
├── LICENSE
│
├── results/
│   ├── reconhecimento.txt
│   ├── medusa_ftp.txt
│   ├── medusa_dvwa.txt
│   ├── hydra_dvwa.txt
│   ├── enum4linux_users_raw.txt
│   └── medusa_smb_spray.txt
│
├── wordlists/
│   ├── user.txt
│   ├── pass.txt
│   └── smb_users.txt
│
└── images/
    ├── ambiente/
    ├── ftp/
    ├── dvwa/
    └── smb/
```

### Wordlists utilizadas

| Arquivo | Finalidade |
|---|---|
| `user.txt` | Lista de usuários para FTP e DVWA |
| `pass.txt` | Lista de senhas comuns e fracas |
| `smb_users.txt` | Usuários extraídos durante a enumeração SMB |

Os caminhos utilizados nos comandos são relativos à raiz do repositório, facilitando a reprodução do laboratório.

---

# 🔎 Resultados das atividades

## 1. Auditoria de autenticação FTP (Porta 21)

**Objetivo:** Identificar credenciais fracas no serviço FTP.

**Execução:** Utilizei o Nmap para identificar o serviço disponível e o Medusa para realizar testes automatizados de autenticação.

### 1.1. Reconhecimento do serviço

O Nmap identificou o serviço `vsftpd 2.3.4` operando na porta 21.

**Comando utilizado:**

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.102 \
-oN results/reconhecimento.txt
```

### 1.2. Teste de autenticação com Medusa

Após identificar o serviço FTP, utilizei o Medusa para realizar tentativas de autenticação com as wordlists preparadas.

**Comando utilizado:**

```bash
medusa -h 192.168.56.102 \
-U wordlists/user.txt \
-P wordlists/pass.txt \
-M ftp -t 6 \
-O results/medusa_ftp.txt
```

**Resultado:** O Medusa realizou os testes e identificou credenciais válidas no serviço FTP. Foram encontradas duas combinações de acesso: o usuário `msfadmin` com a senha `msfadmin` e o usuário `ftp` com a senha `12345`.

*(Nota: Embora eu não tenha registrado no arquivo de log as outras senhas que também deram certo com o usuário ftp, todas elas podem ser visualizadas e atestadas na evidência 02_medusa_ftp_contas_e_senhas_encontradas.png)*

Posteriormente, realizei a validação manual de ambas as credenciais por meio de conexões FTP, confirmando os acessos bem-sucedidos, conforme demonstrado na imagem `images/ftp/04_ftp_login_validado.png`.

### 1.3. Evidências

- `images/ftp/01_nmap_portas_encontradas.png` — Reconhecimento das portas e serviços disponíveis.
- `images/ftp/02_medusa_ftp_contas_e_senhas_encontradas.png` — Resultado do teste de autenticação com Medusa.
- `images/ftp/03_resultado_medusa_ftp.png` — Resultado do que foi salvo no arquivo medusa_ftp.txt.
- `images/ftp/04_ftp_login_validado.png` — Validação manual dos acessos FTP.
- `images/ftp/05_resultado_porta_encontradas.png` — Resultado do que foi salvo no arquivo reconhecimento.txt.

---

## 2. Análise de autenticação Web com DVWA

**Objetivo:** Avaliar a robustez do mecanismo de autenticação de uma aplicação web frente a tentativas automatizadas de login.

Para essa etapa, utilizamos o DVWA (Damn Vulnerable Web Application), uma aplicação intencionalmente vulnerável desenvolvida para estudos de segurança.

Inicialmente, realizei os testes utilizando o Medusa.

### 2.1. Execução do teste com Medusa

Utilizei o módulo `web-form` para automatizar as tentativas de autenticação no formulário de login do DVWA.

**Comando utilizado:**

```bash
medusa -h 192.168.56.102 \
-U wordlists/user.txt \
-P wordlists/pass.txt \
-M web-form \
-m PAGE:"/dvwa/login.php" \
-m FORM:"username=^USER^&password=^PASS^&Login=Login" \
-m "Fail:Login failed" \
-t 4 \
-O results/medusa_dvwa.txt
```

**Resultado:** Durante a execução, o Medusa apresentou **falsos positivos**, indicando autenticações bem-sucedidas para todos os usuários da wordlist (`admin`, `msfadmin`, `root` e `ftp`), mesmo utilizando a senha incorreta `12345`.

**Análise do problema:**

Ao analisar os resultados, identifiquei que a ferramenta estava interpretando incorretamente as respostas HTTP retornadas pela aplicação.

O falso positivo ocorreu devido ao comportamento dos redirecionamentos HTTP (Status 302) utilizados pelo DVWA ao apresentar mensagens de erro. Como o Medusa não interpretou corretamente o redirecionamento e não identificou a string `"Login failed"` na resposta inicial, considerou equivocadamente que a autenticação havia sido bem-sucedida.

### 2.2. Repetição do teste utilizando Hydra

Após identificar os falsos positivos na execução do Medusa, utilizei uma segunda ferramenta, o Hydra, para repetir os testes de autenticação e obter resultados mais precisos.

Utilizei o módulo `http-post-form`, configurando uma condição de falha baseada na mensagem apresentada pelo DVWA quando as credenciais são inválidas.

**Comando utilizado:**

```bash
hydra -L wordlists/user.txt \
-P wordlists/pass.txt \
192.168.56.102 http-post-form \
"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed" \
-o results/hydra_dvwa.txt
```

**Resultado:** O Hydra identificou a seguinte combinação de credenciais:

| Campo | Resultado |
|---|---|
| Usuário | `admin` |
| Senha | `password` |

Posteriormente, realizei a validação manual diretamente na interface web do DVWA, confirmando que as credenciais identificadas permitiam o acesso à aplicação.

### 2.3. Comparação entre Medusa e Hydra

| Critério | Medusa | Hydra |
|---|---|---|
| Módulo utilizado | `web-form` | `http-post-form` |
| Critério de falha | String configurada em `Fail:` | Mensagem `Login failed` |
| Resultado | Apresentou falsos positivos | Identificou uma combinação válida |
| Precisão observada | Inconsistente neste cenário | Confirmada manualmente |
| Validação | Necessitou de investigação adicional | Confirmada na interface web |

**Conclusão técnica:**

A precisão da auditoria depende da capacidade da ferramenta de lidar com o fluxo HTTP da aplicação. O Medusa falhou ao não processar corretamente os redirecionamentos e a sessão do DVWA, gerando falsos positivos. O Hydra lidou com o fluxo adequadamente e identificou a credencial verdadeira. Isso reforça que resultados automatizados exigem validação manual, conforme comprovado pela tentativa de login falha no navegador.

### 2.4. Evidências

- `images/dvwa/01_hydra_dvwa_sucesso.png` — Resultado do Hydra identificando as credenciais.
- `images/dvwa/02_medusa_falso_positivo.png` — Terminal mostrando os falsos positivos apresentados pelo Medusa.
- `images/dvwa/03_dvwa_login_manual_failed.png` — Mensagem de falha apresentada pela aplicação para credenciais incorretas.
- `images/dvwa/04_dvwa_login_manual_succeed.png` — Interface do DVWA autenticação bem-sucedida.
- `images/dvwa/05_dvwa_login_manual_succeed_pos_login.png` — Interface do DVWA após autenticação bem-sucedida.
- `images/dvwa/06_resultado_dvwa_txt.png` — Terminal mostrando o conteúdo dos arquivos .txt com os resultados salvos do Medusa e Hydra.

---

## 3. Análise de segurança SMB (Password Spraying)

**Objetivo:** Enumerar usuários disponíveis no serviço SMB e testar uma senha comum contra múltiplas contas.

**Execução:** Utilizei o Enum4linux para realizar a enumeração de usuários, comandos de processamento de texto via CLI para organizar os resultados e o Medusa, por meio do módulo `smbnt`, para executar o teste de Password Spraying.

> **Conceito:** Password Spraying é uma técnica que consiste em testar uma única senha comum contra múltiplos usuários, reduzindo as chances de bloqueio de conta em comparação com tentativas repetidas de força bruta contra um único usuário.

### 3.1. Enumeração e tratamento de dados

Inicialmente, utilizei o Enum4linux para extrair informações sobre os usuários disponíveis no serviço SMB.

**Extração dos usuários:**

```bash
enum4linux -U 192.168.56.102 | tee results/enum4linux_users_raw.txt
```

Após a extração, utilizei ferramentas de processamento de texto do Linux para filtrar e organizar os nomes dos usuários encontrados.

**Tratamento da wordlist:**

```bash
grep "user:" results/enum4linux_users_raw.txt | cut -d'[' -f2 | cut -d']' -f1 | sort -u > wordlists/smb_users.txt
```

O comando utiliza:

- `grep`: filtra as linhas que contêm informações de usuários.
- `cut`: extrai os nomes localizados entre colchetes.
- `sort -u`: organiza os resultados e remove duplicatas.
- `>`: salva a lista processada no arquivo `smb_users.txt`.

**Evidências:**

- `images/smb/01_enum4linux_usuarios_parte_1.png` — Comando da enumeração de usuários.
- `images/smb/01_enum4linux_usuarios_parte_2.png` — Resultado da enumeração de usuários.
- `images/smb/02_extracao_usuarios_smb.png` — Tratamento dos dados e criação da wordlist.
- `images/smb/03_wordlist_smb_users.png` — Resultado da wordlist enum4linux_users_raw.txt.


### 3.2. Execução do Password Spraying com Medusa

Após organizar os usuários identificados, utilizei o Medusa para testar uma senha comum contra as contas encontradas.

**Comando utilizado:**

```bash
medusa -h 192.168.56.102 \
-U wordlists/smb_users.txt \
-p "msfadmin" \
-M smbnt -t 6 \
-O results/medusa_smb_spray.txt
```

**Resultado:** O Medusa encontrou uma credencial válida para o usuário `msfadmin`, identificando acesso administrativo ao compartilhamento `ADMIN$`.

Resultado apresentado pela ferramenta:

```text
ACCOUNT FOUND: [smbnt]
Host: 192.168.56.102
User: msfadmin
Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

O resultado demonstrou que a combinação de usuário e senha utilizada permitia acesso ao serviço SMB com privilégios administrativos no ambiente de laboratório.

### 3.3. Validação manual utilizando SMBClient

Após identificar as credenciais `msfadmin:msfadmin`, realizei uma validação manual utilizando o `smbclient` para confirmar o acesso ao servidor SMB.

**Listagem dos compartilhamentos disponíveis:**

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

A execução permitiu visualizar os compartilhamentos disponibilizados pelo serviço, incluindo:

- `print$`
- `tmp`
- `opt`
- `ADMIN$`
- `msfadmin`

**Acesso ao compartilhamento `/tmp`:**

```bash
smbclient //192.168.56.102/tmp -U msfadmin
```

Após a autenticação, foi possível obter um shell interativo do SMBClient:

```text
smb: \>
```

Essa etapa confirmou manualmente o acesso ao serviço e permitiu verificar os compartilhamentos disponíveis.

### 3.4. Evidências

- `images/smb/01_enum4linux_usuarios_parte_1.png` — Execução do `enum4linux` e salvamento da saída bruta.
- `images/smb/01_enum4linux_usuarios_parte_2.png` — Usuários identificados e seus respectivos RIDs.
- `images/smb/02_extracao_usuarios_smb.png` — Extração dos nomes de usuários para criação da wordlist.
- `images/smb/03_wordlist_smb_users.png` — Wordlist `smb_users.txt` validada.
- `images/smb/04_medusa_smb_spray.png` — Execução do Password Spraying com o Medusa.
- `images/smb/05_medusa_resultado_txt.png` — Conteúdo do arquivo de resultados do Medusa.
- `images/smb/06_smbclient_listagem.png` — Listagem dos compartilhamentos SMB disponíveis.
- `images/smb/07_smbclient_shell.png` — Acesso interativo ao compartilhamento `tmp` com o `smbclient`.

---

# 🧠 Lições aprendidas

Durante o desenvolvimento do projeto, foi possível compreender na prática diferentes aspectos relacionados à auditoria de segurança.

**1. A interpretação das respostas importa tanto quanto a execução dos comandos.**

A comparação entre Medusa e Hydra demonstrou que ferramentas automatizadas podem apresentar resultados inconsistentes.

**2. A enumeração auxilia na identificação de possíveis alvos.**

O uso do Enum4linux permitiu identificar informações sobre os usuários disponíveis no serviço SMB, tornando os próximos testes mais direcionados.

**3. O processamento de dados via CLI é importante.**

A utilização de ferramentas como `grep`, `cut` e `sort` demonstrou como informações extraídas de serviços podem ser filtradas, organizadas e transformadas em arquivos úteis para outras ferramentas.

**4. Password Spraying é diferente de força bruta tradicional.**

Enquanto a força bruta tradicional utiliza várias senhas contra uma conta, o Password Spraying utiliza uma senha contra várias contas.

**5. A validação manual é indispensável.**

Resultados apresentados por ferramentas automatizadas precisam ser investigados e confirmados antes de serem considerados evidências de uma vulnerabilidade.

**6. Conhecer as limitações das ferramentas é fundamental.**

A utilização de diferentes ferramentas e a comparação dos resultados permitiram compreender que nenhuma ferramenta deve ser considerada infalível.

**7. Senhas fracas representam riscos de segurança.**

Credenciais simples, previsíveis ou reutilizadas podem facilitar acessos não autorizados quando não existem mecanismos adequados de proteção.

---

# 🛡️ Mitigações e recomendações

Com base nos cenários analisados, algumas medidas podem reduzir os riscos identificados.

### 1. FTP

- Substituir o FTP tradicional por protocolos seguros, como SFTP ou FTPS.
- Desabilitar contas padrão.
- Implementar políticas de senhas fortes.
- Restringir o acesso ao serviço apenas a usuários autorizados.
- Monitorar tentativas consecutivas de autenticação.

### 2. Aplicações Web

- Implementar limitação de tentativas de autenticação (Rate Limiting).
- Utilizar autenticação multifator (MFA).
- Adotar mecanismos de detecção de bots e CAPTCHA quando apropriado.
- Monitorar tentativas consecutivas de login malsucedidas.
- Implementar políticas de bloqueio temporário de contas.
- Gerenciar corretamente sessões e cookies de autenticação.

### 3. SMB

- Utilizar senhas fortes, únicas e não reutilizadas.
- Restringir o acesso ao SMB a redes confiáveis.
- Desabilitar protocolos SMB obsoletos.
- Aplicar o princípio do menor privilégio.
- Monitorar tentativas suspeitas de autenticação e enumeração.

### 4. Recomendações gerais

- Manter sistemas e serviços atualizados.
- Monitorar logs de autenticação.
- Configurar alertas para atividades suspeitas.
- Implementar políticas de segurança.
- Promover a conscientização dos usuários.
- Adotar autenticação multifator sempre que possível.

## 🔎 Vulnerabilidades associadas — CWE

As categorias abaixo representam referências relacionadas aos problemas estudados no laboratório.

| Achado | CWE | Descrição |
|---|---|---|
| Credenciais fracas | CWE-521 | Weak Password Requirements |
| Ausência de limitação de tentativas | CWE-307 | Improper Restriction of Excessive Authentication Attempts |
| Exposição de informações de usuários | CWE-200 | Exposure of Sensitive Information |

---

# ⚠️ Segurança e responsabilidade

Todas as atividades deste projeto foram realizadas em um ambiente virtual isolado, utilizando máquinas configuradas intencionalmente para fins de aprendizado e experimentação.

Nenhum teste foi direcionado a sistemas, redes ou serviços de terceiros.

As ferramentas e técnicas apresentadas devem ser utilizadas exclusivamente em ambientes próprios ou mediante autorização explícita dos responsáveis.

---

# 📚 Referências

- [Kali Linux — Documentação oficial](https://www.kali.org/docs/)
- [Medusa — Repositório oficial](https://github.com/jmk-foofus/medusa)
- [Hydra — Repositório oficial](https://github.com/vanhauser-thc/thc-hydra)
- [Metasploitable 2 — Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Nmap — Documentação oficial](https://nmap.org/book/man.html)
- [Enum4linux — Repositório](https://github.com/CiscoCXSecurity/enum4linux)
- [MITRE CWE — Common Weakness Enumeration](https://cwe.mitre.org/)

---

# 👨‍💻 Autor

**Lorenzo Bruscato**

Estudante de Ciência da Computação, interessado em Cibersegurança, infraestrutura e redes de computadores.

Este projeto foi desenvolvido com o objetivo de aplicar conhecimentos práticos em auditoria de segurança, testes de autenticação e análise de vulnerabilidades.

**GitHub:** [LorenzoBruscato](https://github.com/LorenzoBruscato)

**Repositório:** [Auditoria de Segurança com Kali Linux, Medusa e DVWA](https://github.com/LorenzoBruscato/auditoria-seguranca-kali-medusa)