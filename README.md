# 🔐 Estudo Prático de Segurança com Kali Linux, Medusa e DVWA

![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Linux](https://img.shields.io/badge/OS-Kali%20Linux-blue)
![Security](https://img.shields.io/badge/Área-Cibersegurança-red)
![Ambiente](https://img.shields.io/badge/Ambiente-Controlado-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

> 🎓 **Instituição:** [DIO — Digital Innovation One](https://www.dio.me/)  
> **Formação:** Bootcamp Santander Cibersegurança do Zero à Prática  
> **Projeto:** Desafio prático de auditoria de segurança com Kali Linux, Medusa e DVWA

## 📌 Sobre o projeto

Este projeto procura documentar a implementação de uma auditoria prática de segurança em um ambiente virtual controlado, com foco na análise e documentação de vulnerabilidades, mitigação, recomendações e lições aprendidas.

O laboratório foi desenvolvido utilizando **Kali Linux, Metasploitable 2 e Damn Vulnerable Web Application (DVWA)** e ferramentas como Medusa, Hydra, Nmap e Enum4linux.

Durante o desenvolvimento, foram realizados testes simulados envolvendo:

- Ataque de força bruta em serviços FTP.
- Automação de tentativas em formulários web (DVWA).
- Enumeração de usuários.
- Password Spraying em serviços SMB.
- Validação manual das credenciais identificadas.

Todas as atividades foram realizadas exclusivamente em máquinas virtuais conectadas por uma rede isolada (Host-Only), com finalidade educacional.

## 🎯 Objetivos

- [x] Configurar um laboratório virtual para auditoria de segurança.
- [x] Validar a comunicação entre as máquinas virtuais.
- [x] Criar e organizar wordlists para os testes.
- [x] Identificar serviços expostos utilizando Nmap.
- [x] Realizar testes de autenticação no serviço FTP.
- [x] Avaliar mecanismos de autenticação web utilizando DVWA.
- [x] Realizar enumeração de usuários em serviços SMB.
- [x] Executar testes de Password Spraying.
- [x] Validar manualmente os acessos identificados.
- [x] Documentar evidências e propor medidas de mitigação.

## 🛠️ Tecnologias e ferramentas

### Ferramentas de auditoria

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional |
| Metasploitable 2 | Máquina virtual vulnerável |
| DVWA | Aplicação web vulnerável para estudos |
| Nmap | Reconhecimento de portas e serviços |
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

**Nota:** Os endereços IP `192.168.56.x` pertencem à sub-rede utilizada pelo adaptador Host-Only do VirtualBox. Eles foram mantidos na documentação para facilitar a reprodução e a compreensão da configuração do ambiente.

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

---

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

---

### Preparação do ambiente

Para garantir a comunicação e o isolamento do laboratório, validei a configuração de rede utilizando os comandos `ifconfig` e `ping`.

Os testes confirmaram a comunicação bidirecional entre Kali Linux e Metasploitable 2, com 0% de perda de pacotes na interface Host-Only.

**Evidências:**

- [01_kali_ip.png](images/ambiente/01_kali_ip.png)  — IP da máquina virtual do Kali
- [02_metasploitable_ip.png](images/ambiente/02_metasploitable_ip.png) — IP da máquina virtual do Metasploitable
- [03_ping_host_only_do_Kali_para_Metasploitable2.png](images/ambiente/03_ping_host_only_do_Kali_para_Metasploitable2.png) — Ping do Kali para o Metasploitable
- [04_ping_host_only_do_Metasploitable2_para_Kali.png](images/ambiente/04_ping_host_only_do_Metasploitable2_para_Kali.png) — Ping do Metasploitable para o Kali

### Preparação da wordlist

As wordlists foram criadas para serem usadas nos testes de ataque de força bruta, com usuários e senhas comuns encontrados em ambientes reais.

**Criação das wordlists de usuários e senhas**

```bash
# Criando lista de usuários
echo -e "admin\nmsfadmin\nroot\nftp" >  wordlists/user.txt

# Criando lista de senhas
echo -e "12345\nmsfadmin\nadmin\nroot\nqwerty\npassword" > wordlists/pass.txt
```

**Evidências:**

- [05_wordlists_criadas.png](images/ambiente/05_wordlists_criadas.png) - Wordlists criadas
- [06_wordlists_visualizadas.png](images/ambiente/06_wordlists_visualizadas.png) - Visualização das wordlists de usuario e senha

---

# 🔎 Resultados das atividades

## 1. Auditoria de autenticação FTP

**Objetivo:** Realizar um ataque de força bruta no serviço de FTP usando as wordlists criadas.

**Execução:** Utilizei o Nmap para identificar os serviços disponíveis para analisar quais ataques eu poderia utilizar.

### 1.1. Reconhecimento do serviço

Usei o Nmap para fazer uma varredura nos serviços disponíveis no IP do Metasploitable.

**Comando utilizado:**

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.102 \
-oN results/reconhecimento.txt
```

**Resultado:**

21/tcp – FTP: serviço vsftpd 2.3.4, responsável pela transferência de arquivos. Esse foi o serviço escolhido para realizar os testes de força bruta.

22/tcp – SSH: serviço OpenSSH 4.7p1 Debian 8ubuntu1, utilizado para acesso remoto seguro ao sistema.

80/tcp – HTTP: serviço Apache httpd 2.2.8, responsável pela hospedagem e disponibilização de páginas e aplicações web.

139/tcp – NetBIOS-SSN: serviço associado ao Samba, utilizado para compartilhamento de arquivos e comunicação em redes.

445/tcp – SMB: serviço Samba, também relacionado ao compartilhamento de arquivos e recursos na rede.


### 1.2. Teste de autenticação com Medusa

Após identificar o serviço FTP, utilizei o Medusa para realizar o ataque de força bruta às wordlists preparadas.

**Comando utilizado:**

```bash
medusa -h 192.168.56.102 \
-U wordlists/user.txt \
-P wordlists/pass.txt \
-M ftp -t 6 \
-O results/medusa_ftp.txt
```

---

**Parâmetros utilizados:**

- `-h 192.168.56.102`: informa o endereço IP do alvo que será testado.
- `-U wordlists/user.txt`: define o arquivo contendo a lista de nomes de usuários que serão utilizados nas tentativas de autenticação.
- `-P wordlists/pass.txt`: define o arquivo contendo a lista de senhas que serão testadas.
- `-M ftp`: especifica o módulo FTP, indicando ao Medusa qual serviço será utilizado nos testes.
- `-t 6`: define a execução de até 6 tentativas simultâneas.
- `-O results/medusa_ftp.txt`: indica o arquivo onde os resultados da execução serão armazenados.

---

**Resultado:** O Medusa realizou diversas tentativas de autenticação no serviço FTP, combinando os usuários e as senhas presentes nas wordlists. Durante o teste, foram identificadas múltiplas credenciais válidas. Dentre os resultados encontrados, dois foram registrados no arquivo results/medusa_ftp.txt e selecionados para dar continuidade à análise.

### 1.3. Acesso com o FTP

**Comando utilizado:**

```bash
ftp 192.168.56.102
```

> Após estabelecer a conexão, realizei os testes utilizando as duas credenciais salvas no arquivo medusa_ftp.txt ou utilizar qualquer outra credencial encontrada no comando anterior.

---

**Resultado:** Em seguida, realizei a validação manual das duas credenciais por meio de conexões FTP, confirmando que ambas permitiam acesso ao serviço.


### 1.4. Evidências

- [01_nmap_portas_encontradas.png](images/ftp/01_nmap_portas_encontradas.png) — Reconhecimento das portas e serviços disponíveis.
- [02_medusa_ftp_contas_e_senhas_encontradas.png](images/ftp/02_medusa_ftp_contas_e_senhas_encontradas.png) — Resultado do teste de autenticação com Medusa.
- [03_resultado_medusa_ftp.png](images/ftp/03_resultado_medusa_ftp.png) — Resultado salvo no arquivo medusa_ftp.txt.
- [04_ftp_login_validado.png](images/ftp/04_ftp_login_validado.png) — Validação manual dos acessos FTP.
- [05_resultado_porta_encontradas.png](images/ftp/05_resultado_porta_encontradas.png) — Resultado do reconhecimento de portas.

---

## 2. Análise de autenticação Web (DVWA)

**Objetivo:** Verificar como o DVWA se comporta diante de tentativas automatizadas de login, usando as wordlists de usuário e senha.

### 2.1. Execução do teste com Medusa

Comecei utilizando o módulo web-form do Medusa para automatizar as tentativas de autenticação no formulário de login da aplicação.

**Comando utilizado:**

```bash
medusa -h 192.168.56.102 
-U wordlists/user.txt 
-P wordlists/pass.txt 
-M web-form 
-m PAGE:"/dvwa/login.php" 
-m FORM:"username=^USER^&password=^PASS^&Login=Login" 
-m "Fail:Login failed" 
-t 4 
-O results/medusa_dvwa.txt
```

---

**Parâmetros utilizados no comando:**

- `-h 192.168.56.102`: informa o endereço IP da máquina que hospeda a aplicação.
- `-U wordlists/user.txt`: define o arquivo contendo a lista de possíveis nomes de usuário.
- `-P wordlists/pass.txt`: define o arquivo contendo a lista de possíveis senhas.
- `-M web-form`: seleciona o módulo de autenticação por formulário web.
- `-m PAGE:"/dvwa/login.php"`: informa o caminho da página de login da aplicação.
- `-m FORM:"username=^USER^&password=^PASS^&Login=Login"`: define os campos enviados pelo formulário. Os marcadores `^USER^` e `^PASS^` são substituídos pelas combinações de usuários e senhas durante os testes.
- `-m "Fail:Login failed"`: define a mensagem utilizada para identificar tentativas de autenticação mal sucedidas.
- `-t 4`: define a quantidade de tarefas simultâneas durante a execução.
- `-O results/medusa_dvwa.txt`: salva os resultados da execução no arquivo indicado.

---

**Resultado:**

Durante a execução, o Medusa apresentou **falsos positivos**, **indicando** autenticações bem-sucedidas para todos os usuários da wordlist (`admin`, `msfadmin`, `root` e `ftp`), mesmo utilizando a senha incorreta `12345`.

**Por que o falso positivo?**

O DVWA estava no nível High, e nesse nível a aplicação exige um user_token único a cada requisição. O comando do Medusa foi montado apenas com os campos username, password e Login, sem enviar esse token. Sem o token, o servidor rejeita o pacote de uma forma diferente da mensagem Login failed que eu havia configurado como critério de falha. Como o Medusa não reconhecia essa resposta como falha, ele passou a interpretar as tentativas incorretas como autenticações bem-sucedidas — daí os falsos positivos para todos os usuários.

Na prática, o critério de falha que eu defini não cobria a resposta real da aplicação no nível High. Por isso, precisei verificar os resultados manualmente e compará-los com outra ferramenta antes de tirar qualquer conclusão.

### 2.2. Repetição do teste utilizando Hydra

Depois de identificar os falsos positivos na execução do Medusa, decidi repetir os testes com uma segunda ferramenta, o Hydra, para ter uma segunda opinião sobre o comportamento da aplicação.

Usei o módulo http-post-form, configurando uma condição de falha baseada na mensagem que a aplicação web apresenta quando as credenciais são inválidas.

**Comando utilizado:**

```bash
hydra -L wordlists/user.txt 
-P wordlists/pass.txt 
192.168.56.102 http-post-form 
"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed" 
-o results/hydra_dvwa.txt
```

---

**Parâmetros utilizados no comando:**

- `-L wordlists/user.txt`: arquivo contendo a lista de possíveis nomes de usuário.
- `-P wordlists/pass.txt`: arquivo contendo a lista de possíveis senhas.
- `192.168.56.102`: endereço IP da máquina Metasploitable 2.
- `http-post-form`: módulo utilizado para realizar tentativas de autenticação por meio de um formulário HTTP POST.
- `/dvwa/login.php`: caminho da página de login do DVWA.
- `username=^USER^`: campo em que a Hydra insere cada nome de usuário da lista.
- `password=^PASS^`: campo em que a Hydra insere cada senha da lista.
- `Login=Login`: parâmetro enviado pelo formulário para realizar a tentativa de autenticação.
- `Login failed`: mensagem utilizada pela Hydra para identificar uma tentativa de login malsucedida.
- `-o results/hydra_dvwa.txt`: salva os resultados da execução no arquivo indicado.
---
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
| Identificação de falha | String configurada em `Fail:` | Mensagem `Login failed` |
| Token Anti-CSRF (`user_token`) | Não incluído no comando | Não incluído no comando |
| Resultado obtido | Apresentou possíveis falsos positivos | Identificou uma combinação de credenciais válida |
| Precisão dos resultados | Inconsistente neste cenário | Resultado confirmado manualmente |
| Validação | Exigiu investigação adicional | Confirmada pela interface web |

**Resultado:**

Os testes mostraram que a escolha e a configuração das ferramentas de auditoria influenciam diretamente a confiabilidade dos resultados. O Medusa apresentou falsos positivos por causa da inconsistência na identificação das respostas de falha, agravada pela exigência do **user_token** no **High**, enquanto o Hydra identificou a combinação admin:password, que depois confirmei por meio de autenticação manual na aplicação.

Na prática, isso evidenciou a importância de validar manualmente as credenciais identificadas, sem tratar o resultado da ferramenta como prova definitiva de acesso.


### 2.4. Evidências

- [01_hydra_dvwa_sucesso.png](images/dvwa/01_hydra_dvwa_sucesso.png) — Resultado do Hydra identificando as credenciais.
- [02_medusa_falso_positivo.png](images/dvwa/02_medusa_falso_positivo.png) — Terminal mostrando os falsos positivos apresentados pelo Medusa.
- [03_dvwa_login_manual_failed.png](images/dvwa/03_dvwa_login_manual_failed.png) — Mensagem de falha apresentada pela aplicação para credenciais incorretas.
- [04_dvwa_login_manual_succeed.png](images/dvwa/04_dvwa_login_manual_succeed.png) — Interface do DVWA com a autenticação bem-sucedida.
- [05_dvwa_login_manual_succeed_pos_login.png](images/dvwa/05_dvwa_login_manual_succeed_pos_login.png) — Interface do DVWA após autenticação bem-sucedida.
- [06_resultado_dvwa_txt.png](images/dvwa/06_resultado_dvwa_txt.png) — Terminal exibindo os resultados de autenticação bem-sucedida do Medusa e Hydra.
- [07_dvwa_security_high.png](images/dvwa/07_dvwa_security_high.png) — Nível de segurança do DVWA configurado em **High**.

---

## 3. Análise de segurança SMB (Password Spraying)

**Objetivo:** Enumerar usuários disponíveis no serviço SMB e testar uma senha comum contra múltiplas contas.

**Execução:** Utilizei o Enum4linux para realizar a enumeração de usuários, comandos de processamento de texto via CLI para organizar os resultados e o Medusa, por meio do módulo `smbnt`, para executar o teste de Password Spraying.

> **Conceito:** Password Spraying é uma técnica que consiste em testar uma única senha comum contra múltiplos usuários, reduzindo as chances de bloqueio de conta em comparação com tentativas repetidas de força bruta contra um único usuário.

### 3.1. Enumeração e tratamento de dados

Comecei usando o Enum4linux para extrair informações sobre os usuários disponíveis no serviço SMB.

**Extração dos usuários:**

```bash
enum4linux -U 192.168.56.102 | tee results/enum4linux_users_raw.txt
```

Depois da extração, usei ferramentas de processamento de texto do Linux para filtrar e organizar os nomes dos usuários encontrados.

**Tratamento da wordlist:**

```bash
grep "user:" results/enum4linux_users_raw.txt | cut -d'[' -f2 | cut -d']' -f1 | sort -u > wordlists/smb_users.txt
```
---
**Parâmetros utilizados no comando:**

- `grep`: filtra as linhas que contêm informações de usuários.
- `cut`: extrai os nomes localizados entre colchetes.
- `sort -u`: organiza os resultados e remove duplicatas.
- `>`: salva a lista processada no arquivo `smb_users.txt`.

---

**Resultado:** O arquivo foi formatado como uma wordlist contendo apenas os nomes dos usuários que serão usados no Password Spraying.


### 3.2. Execução do Password Spraying com Medusa

Depois de organizar os usuários identificados, usei o Medusa para testar uma senha comum contra as contas encontradas.

**Comando utilizado:**

```bash
medusa -h 192.168.56.102 
-U wordlists/smb_users.txt 
-p "msfadmin" 
-M smbnt 
-t 6 
-O results/medusa_smb_spray.txt
```

---

**Parâmetros utilizados no comando:**

- `-h 192.168.56.102`: informa o endereço IP da máquina Metasploitable 2.
- `-U wordlists/smb_users.txt`: define o arquivo contendo a lista de possíveis nomes de usuário.
- `-p "msfadmin"`: define **uma única senha** a ser testada contra todos os usuários.
- `-M smbnt`: seleciona o módulo responsável por realizar a autenticação no serviço SMB/NT.
- `-t 6`: define a quantidade de tarefas simultâneas durante a execução.
- `-O results/medusa_smb_spray.txt`: salva os resultados da execução no arquivo indicado.

> **Maiúsculo ou minúsculo?**
> É o `p` minúsculo que caracteriza o Password Spraying. Caso fosse `-P` (como foi no FTP), o Medusa leria uma wordlist de senhas.

---

**Resultado:** O Medusa encontrou uma credencial válida para o usuário `msfadmin`, identificando acesso administrativo ao compartilhamento `ADMIN$`.

**Saída da ferramenta:**

```text
ACCOUNT FOUND: [smbnt]
Host: 192.168.56.102
User: msfadmin
Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

**Análise:** Na prática, isso mostrou que a combinação de usuário e senha utilizada permitia acesso ao serviço SMB com privilégios administrativos no ambiente de laboratório.


### 3.3. Validação manual utilizando SMBClient

Após identificar as credenciais `msfadmin:msfadmin`, fiz uma validação manual com o `smbclient` para confirmar o acesso ao servidor SMB.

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

**Resultado:** Essa etapa confirmou manualmente o acesso ao serviço e permitiu verificar os compartilhamentos disponíveis para quem é administrador do sistema.

### 3.4. Evidências

- [01_enum4linux_usuarios_parte_1.png](images/smb/01_enum4linux_usuarios_parte_1.png) — Execução do `enum4linux` e salvamento da saída bruta.
- [01_enum4linux_usuarios_parte_2.png](images/smb/01_enum4linux_usuarios_parte_2.png) — Usuários identificados e seus respectivos RIDs.
- [02_extracao_usuarios_smb.png](images/smb/02_extracao_usuarios_smb.png) — Extração dos nomes de usuários para criação da wordlist.
- [03_wordlist_smb_users.png](images/smb/03_wordlist_smb_users.png) — Wordlist `smb_users.txt` validada.
- [04_medusa_smb_spray.png](images/smb/04_medusa_smb_spray.png) — Execução do Password Spraying com o Medusa.
- [05_medusa_resultado_txt.png](images/smb/05_resultado_medusa_smb.png) — Conteúdo do arquivo de resultados do Medusa.
- [06_smbclient_listagem.png](images/smb/06_smbclient_listagem.png) — Listagem dos compartilhamentos SMB disponíveis.
- [07_smbclient_shell.png](images/smb/07_smbclient_shell.png) — Acesso interativo ao compartilhamento `tmp` com o `smbclient`.

---

# 🧠 Lições aprendidas

Durante o desenvolvimento do projeto, foi possível compreender na prática diferentes aspectos relacionados à auditoria de segurança.

## **1. A interpretação das respostas importa tanto quanto a execução dos comandos**

A comparação entre Medusa e Hydra demonstrou a importância de não recorrer apenas a uma ferramenta para realizar uma análise ou um teste.

## **2. A enumeração auxilia na identificação de possíveis alvos**

O uso do Enum4linux permitiu identificar informações sobre os usuários disponíveis no serviço SMB, tornando os próximos testes mais direcionados.

## **3. O processamento de dados via CLI é importante**

A utilização de ferramentas como `grep`, `cut` e `sort` demonstrou como informações extraídas de serviços podem ser filtradas, organizadas e transformadas em arquivos úteis para outras ferramentas, como fizemos ao criar uma nova wordlist para o ataque SMB.

## **4. Password Spraying é diferente de força bruta**

Enquanto a força bruta utiliza uma wordlist de senhas contra um usuário, o Password Spraying utiliza uma única senha contra uma wordlist de usuários.

## **5. A validação manual é indispensável**

Todos os resultados devem ser verificados antes de serem documentados e aceitos como verdade.

## **6. Conhecer as limitações das ferramentas**

A utilização de diferentes ferramentas e a comparação dos resultados permitiram compreender que nenhuma ferramenta deve ser considerada infalível. O falso positivo do Medusa, por exemplo, foi uma surpresa na prática.

## **7. Senhas fracas representam riscos de segurança**

Credenciais simples, previsíveis ou reutilizadas podem facilitar acessos não autorizados quando não existem mecanismos adequados de proteção. **Nas nossas execuções, usamos as mesmas wordlists para FTP, DVWA e SMB, o que acabou sendo um exemplo prático disso.**

---

# 🛡️ Mitigações e recomendações

Com base nos cenários analisados, reuni abaixo algumas medidas que podem reduzir os riscos identificados. A ideia não é esgotar o tema, mas apontar o que faria diferença real em cada serviço testado.

### 1. FTP

- Substituir o FTP tradicional por protocolos seguros, como SFTP ou FTPS.
- Desabilitar contas padrão.
- Implementar políticas de senhas fortes.
- Restringir o acesso ao serviço apenas a usuários autorizados.
- Monitorar tentativas consecutivas de autenticação.

> No FTP, o serviço foi encontrado com credenciais fracas e sem qualquer barreira às tentativas repetidas. Trocar o protocolo por uma versão segura e eliminar contas padrão já reduziria boa parte da superfície de ataque.

### 2. Aplicações Web (DVWA)

- Implementar limitação de tentativas de autenticação (Rate Limiting).
- Utilizar autenticação multifator (MFA).
- Adotar mecanismos de detecção de bots e CAPTCHA quando apropriado.
- Monitorar tentativas consecutivas de login malsucedidas.
- Implementar políticas de bloqueio temporário de contas.
- Gerenciar corretamente sessões e cookies de autenticação.

> No DVWA, ficou claro que a aplicação aceitava muitas tentativas de login sem bloqueio. Rate limiting e MFA teriam dificultado bastante o teste automatizado, e o monitoramento de falhas consecutivas ajudaria a identificar o comportamento suspeito antes que virasse acesso.

### 3. SMB

- Utilizar senhas fortes, únicas e não reutilizadas.
- Restringir o acesso ao SMB a redes confiáveis.
- Desabilitar protocolos SMB obsoletos.
- Aplicar o princípio do menor privilégio.
- Monitorar tentativas suspeitas de autenticação e enumeração.

> O caso do SMB foi o mais direto: a mesma senha funcionou para várias contas e a enumeração prévia deixou claro quem eram os alvos. Senhas únicas e a restrição do serviço a redes confiáveis teriam quebrado essa lógica.

### 4. Recomendações gerais

- Manter sistemas e serviços atualizados.
- Monitorar logs de autenticação.
- Configurar alertas para atividades suspeitas.
- Implementar políticas de segurança.
- Promover a conscientização dos usuários.
- Adotar autenticação multifator sempre que possível.

> A maioria dos problemas encontrados não vem de falhas complexas, mas de configurações básicas deixadas de lado. Atualização, monitoramento e políticas claras resolvem boa parte do que foi visto aqui.

--- 

# 🔎 Vulnerabilidades associadas — CWE

As categorias abaixo representam referências relacionadas aos problemas estudados no laboratório.

| Achado | CWE | Descrição |
|---|---|---|
| Credenciais fracas | CWE-521 | Weak Password Requirements |
| Ausência de limitação de tentativas | CWE-307 | Improper Restriction of Excessive Authentication Attempts |
| Exposição de informações de usuários | CWE-200 | Exposure of Sensitive Information |

---

# ⚠️ Segurança e responsabilidade

Todas as atividades deste projeto foram realizadas em um ambiente virtual isolado, com fins exclusivamente didáticos, utilizando máquinas configuradas intencionalmente para aprendizado e experimentação.

Nenhum teste foi direcionado a sistemas, redes ou serviços de terceiros.

As ferramentas e técnicas apresentadas devem ser utilizadas apenas em ambientes próprios ou mediante autorização explícita.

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

**GitHub:** [LorenzoBruscato](https://github.com/LorenzoBruscato)

**Repositório:** [Auditoria de Segurança com Kali Linux, Medusa e DVWA](https://github.com/LorenzoBruscato/auditoria-seguranca-kali-medusa)
