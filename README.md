# BootCamp Santander Cibersegurança 2026
### Desafio de Projeto - Simulando Brute Force

<a href="https://www.linkedin.com/in/vin%C3%ADcius-de-oliveira-silva-645097194/"><img src="https://static.licdn.com/aero-v1/sc/h/akt4ae504epesldzj74dzred8" alt="LinkedIn Icon" width="14px" height="14px"> LinkedIn</a>

---

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte do BootCamp Santander Cibersegurança 2026, promovido pela [DIO](https://www.dio.me/), com o objetivo de colocar em prática conceitos de segurança da informação, reconhecimento de redes, enumeração de serviços e simulação de ataques de força bruta utilizando o **Kali Linux** e a ferramenta **Medusa**.

O laboratório foi configurado em ambiente virtualizado, utilizando o Oracle VirtualBox, com duas máquinas virtuais: Kali Linux, utilizado como máquina de auditoria, e Metasploitable 2, utilizado como alvo vulnerável.

Os testes foram realizados em ambiente controlado e isolado, permitindo compreender como credenciais fracas e serviços expostos podem representar riscos à segurança de sistemas.

## 🛠️ Tecnologias e Ferramentas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional utilizado para os testes de segurança |
| Metasploitable 2 | Máquina virtual vulnerável utilizada como alvo |
| Oracle VirtualBox | Virtualização das máquinas |
| Nmap | Reconhecimento de rede e identificação de portas e serviços |
| Medusa | Auditoria de credenciais e simulação de força bruta |
| enum4linux | Enumeração de informações de compartilhamento SMB e ambiente Windows/Samba |
| FTP | Protocolo utilizado para testar autenticação |
| SMB | Protocolo utilizado para testar autenticação e enumeração de usuários |

## 🖥️ 1. Configuração do Ambiente

Inicialmente, foram configuradas duas máquinas virtuais no Oracle VirtualBox:

- **Kali Linux:** máquina utilizada para executar as ferramentas de reconhecimento e auditoria.
- **Metasploitable 2:** máquina de destino, contendo serviços intencionalmente vulneráveis.

As máquinas foram conectadas por uma rede virtual isolada, permitindo a comunicação entre elas sem a necessidade de expor o laboratório à rede externa.

Para verificar a conectividade local no Kali Linux, foi executado:

```bash
ping -c 3 127.0.0.1
```

O endereço IP identificado para a máquina Metasploitable 2 foi `192.168.56.101`.

**Evidência:**

![Configuração das máquinas virtuais](images/1_VMs_Kali_Metasploitable.png)

## 🔎 2. Reconhecimento e Identificação de Serviços com Nmap

Com o ambiente configurado, foi realizado o reconhecimento do alvo utilizando o Nmap, identificando as portas abertas e os serviços disponíveis.

Comando utilizado:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

O parâmetro `-sV` permite identificar as versões dos serviços em execução, enquanto `-p` especifica as portas que serão verificadas.

**Resultados identificados:**

| Porta | Serviço | Versão identificada |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 139 | NetBIOS-SSN | Samba |
| 445 | SMB | Samba |

O reconhecimento permitiu identificar diferentes serviços disponíveis no alvo, possibilitando selecionar os protocolos que seriam utilizados nas etapas seguintes.

**Evidência:**

![Reconhecimento de portas com Nmap](images/2_Nmap.png)

## 🔐 3. Simulação de Força Bruta no FTP com Medusa

Nesta etapa, foi realizada uma auditoria de autenticação no serviço FTP, utilizando o Medusa para testar combinações de usuários e senhas.

Inicialmente, foi verificada a conexão com o serviço FTP:

```bash
ftp 192.168.56.101
```

O serviço respondeu utilizando o vsftpd 2.3.4.

Em seguida, foi utilizado o Medusa com listas de usuários e senhas:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6 | grep SUCCESS
```

**Descrição dos parâmetros:**

- `-h`: endereço IP do alvo.
- `-U`: arquivo contendo a lista de usuários.
- `-P`: arquivo contendo a lista de senhas.
- `-M`: módulo do serviço que será testado.
- `-t`: quantidade de tentativas simultâneas.
- `grep SUCCESS`: filtra os resultados que indicam autenticação bem-sucedida.

Durante a execução, foi identificada uma combinação válida:

| Serviço | Usuário | Senha |
|---|---|---|
| FTP | msfadmin | msfadmin |

A credencial encontrada foi posteriormente utilizada para validar o acesso ao serviço FTP, que confirmou o login com sucesso.

**Evidência:**

![Teste de força bruta no FTP](images/3_Medusa.png)

## 🌐 4. Teste de Autenticação HTTP com Medusa

Também foi explorada a possibilidade de realizar testes automatizados de autenticação em formulários web, utilizando o módulo HTTP do Medusa.

O objetivo foi compreender como formulários de login podem ser submetidos a tentativas automatizadas de autenticação.

O comando utilizado foi:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:/dvwa/login.php \
-m FORM:"username=^USER^&password=^PASS^&Login=Login" \
-m FAIL="Login failed" -t 6
```

Durante a execução, foram apresentados avisos de parâmetros inválidos (`PAGE`, `FORM` e `FAIL`), indicando a necessidade de ajustar a sintaxe dos parâmetros do módulo HTTP para concluir corretamente a validação.

A captura também registra uma identificação de credencial HTTP no resultado apresentado pelo Medusa. Entretanto, esse cenário deve ser considerado uma tentativa de auditoria, não uma validação completa do formulário DVWA.

**Evidência:**

![Tentativa de auditoria HTTP com Medusa](images/4_Medusa.png)

## 🗂️ 5. Enumeração de Usuários e Informações SMB

Na etapa seguinte, foi utilizada a ferramenta enum4linux para obter informações sobre o serviço SMB/Samba disponibilizado pelo Metasploitable 2.

Comando utilizado:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

O parâmetro `-a` solicita uma enumeração abrangente das informações disponíveis, enquanto `tee` permite salvar a saída em um arquivo e também exibi-la no terminal.

Entre as informações identificadas, destacam-se:

- Nome do grupo de trabalho: `WORKGROUP`.
- Informações relacionadas ao serviço NetBIOS.
- Identificação do ambiente Metasploitable.
- Informações de serviços e compartilhamentos disponíveis.

Essa etapa foi importante para compreender como a enumeração pode auxiliar na identificação de informações úteis durante uma auditoria de segurança.

**Evidência:**

![Enumeração SMB com enum4linux](images/5_enum4linux.png)

## 🔑 6. Simulação de Password Spraying no SMB

Por fim, foi realizada uma simulação de Password Spraying utilizando o módulo SMB do Medusa.

Diferentemente da força bruta tradicional, que pode testar diversas senhas para uma mesma conta, o Password Spraying consiste em testar um conjunto reduzido de senhas comuns em diferentes usuários.

Para o experimento, foi criada uma wordlist contendo senhas de teste:

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

Em seguida, foi executado o Medusa:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Descrição dos parâmetros:**

- `-h`: endereço IP do alvo.
- `-U`: lista de usuários.
- `-P`: lista de senhas utilizadas no teste.
- `-M smbnt`: módulo de autenticação SMB NTLM.
- `-t`: quantidade de tentativas simultâneas por host.
- `-T`: limite de tarefas simultâneas.

Durante a execução, foram identificadas credenciais válidas, incluindo:

| Serviço | Usuário | Senha |
|---|---|---|
| SMB | msfadmin | msfadmin |

O resultado demonstrou como a utilização de senhas fracas ou padrões conhecidos pode comprometer a segurança de diferentes contas de usuário.

**Evidência:**

![Password Spraying com Medusa](images/6_Medusa.png)

## 🛡️ 7. Recomendações de Mitigação

Com base nos experimentos realizados, algumas medidas são fundamentais para reduzir os riscos relacionados a ataques de força bruta e Password Spraying:

1. **Política de senhas fortes:** exigir senhas longas, únicas e difíceis de adivinhar, evitando combinações comuns ou relacionadas ao nome do usuário.
2. **Autenticação multifator (MFA):** implementar uma segunda camada de autenticação para dificultar acessos indevidos mesmo quando uma senha for descoberta.
3. **Limitação de tentativas:** implementar mecanismos de bloqueio temporário, atrasos progressivos e limitação de tentativas de autenticação.
4. **Monitoramento de logs:** acompanhar tentativas consecutivas de login, identificando comportamentos suspeitos e possíveis ataques automatizados.
5. **Desativação de serviços desnecessários:** manter somente os serviços efetivamente utilizados e restringir o acesso aos serviços administrativos.
6. **Atualizações de segurança:** manter sistemas operacionais e serviços atualizados, corrigindo vulnerabilidades conhecidas.
7. **Restrição de acesso SMB e FTP:** limitar a comunicação por meio de regras de firewall e permitir conexões somente de dispositivos autorizados.
8. **Desabilitação de credenciais padrão:** substituir imediatamente usuários e senhas padrões disponibilizados em instalações e configurações iniciais.

## 📚 8. Aprendizados e Conclusão

O desenvolvimento deste projeto proporcionou uma experiência prática sobre reconhecimento de redes, identificação de serviços, enumeração de informações e auditoria de credenciais.

A utilização conjunta do Nmap, Medusa e enum4linux permitiu compreender diferentes etapas de uma avaliação de segurança, desde a identificação de portas abertas até a análise de mecanismos de autenticação.

Um dos principais aprendizados foi perceber que senhas fracas, credenciais padrão e serviços expostos podem representar riscos significativos para a segurança de uma infraestrutura.

Também foi possível compreender a diferença entre ataques de força bruta tradicionais e Password Spraying, além da importância de utilizar ferramentas de auditoria para identificar fragilidades antes que sejam exploradas por pessoas mal-intencionadas.

**Conclusão:** a segurança da informação não depende apenas de ferramentas de proteção, mas também de boas práticas de configuração, políticas de autenticação, monitoramento contínuo e conscientização dos usuários.

---

## 📂 Estrutura do Repositório

```text
📁 desafio-brute-force-medusa/
│
├── README.md
│
└── 📁 images/
    ├── 1_VMs_Kali_Metasploitable.png
    ├── 2_Nmap.png
    ├── 3_Medusa.png
    ├── 4_Medusa.png
    ├── 5_enum4linux.png
    └── 6_Medusa.png
```

## 🔗 Referências

- [DIO - Digital Innovation One](https://www.dio.me/)
- [Kali Linux - Documentação Oficial](https://www.kali.org/)
- [Medusa - Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap - Documentação Oficial](https://nmap.org/book/)
- [DVWA - Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [GitHub - Documentação Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

**BootCamp Santander Cibersegurança 2026 | DIO**

*Projeto desenvolvido para fins educacionais, utilizando exclusivamente um ambiente virtualizado e controlado.*
