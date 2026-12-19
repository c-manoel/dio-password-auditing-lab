# Auditoria de Senhas com Kali Linux e Medusa

## Sobre o projeto

Este projeto foi desenvolvido como parte do desafio da DIO, com o objetivo de estudar mecanismos de autenticação, reconhecer serviços vulneráveis, realizar testes controlados de senhas e compreender medidas de proteção.

O laboratório foi montado em ambiente virtual isolado, utilizando Kali Linux como máquina de auditoria e Metasploitable 2 como sistema alvo.

Os testes foram realizados exclusivamente no ambiente de laboratório.

## Objetivos

- Identificar hosts, portas e serviços disponíveis.
- Investigar mecanismos de autenticação FTP e SSH.
- Utilizar Nmap para reconhecimento.
- Utilizar Medusa em uma simulação controlada de tentativas de autenticação.
- Registrar evidências e interpretar resultados.
- Identificar riscos e propor medidas de mitigação.

## Ambiente

| Componente | Configuração |
|---|---|
| Sistema de auditoria | Kali Linux |
| Sistema alvo | Metasploitable 2 |
| Virtualização | QEMU/KVM |
| Rede virtual | lab-dio |
| IP Kali | 192.168.100.251 |
| IP Metasploitable | 192.168.100.235 |

A rede foi configurada de forma isolada para evitar que os testes afetassem sistemas externos.

## Ferramentas utilizadas

- **Nmap:** reconhecimento de hosts, portas e serviços.
- **Medusa:** simulação controlada de tentativas de autenticação.
- **FTP:** investigação de acesso anônimo e permissões.
- **SSH:** análise de autenticação remota.
- **Linux:** execução dos testes e organização das evidências.

## 1. Reconhecimento

### Descoberta de hosts

Comando:

```bash
nmap -sn 192.168.100.0/24
```

Foram identificados três hosts ativos:

- Gateway virtual.
- Kali Linux.
- Metasploitable 2.

### Identificação de serviços

Comando:

```bash
nmap -sV 192.168.100.235
```

Resultados relevantes:

- 23 portas TCP abertas.
- 977 portas TCP fechadas.
- Serviços FTP, SSH, Telnet, HTTP, SMB e bancos de dados, entre outros.

Serviços FTP identificados:

- Porta 21: vsftpd 2.3.4.
- Porta 2121: ProFTPD 1.3.1.

Também foi identificado SSH na porta 22 e SMB nas portas 139 e 445.

**Evidência:** `evidence/nmap-initial.txt`

## 2. Auditoria FTP

### Identificação do serviço

Comando:

```bash
nmap -sV -p 21 192.168.100.235
```

Resultado: porta 21 aberta, executando vsftpd 2.3.4.

### Verificação de acesso anônimo

Comando:

```bash
nmap -p 21 --script ftp-anon 192.168.100.235
```

Resultado:

```text
Anonymous FTP login allowed (FTP code 230)
```

O servidor permitiu autenticação utilizando o usuário anônimo.

### Teste manual

Foi realizada conexão com o servidor FTP e uma tentativa de listagem de diretório.

Resultados:
- Login anônimo permitido.
- Listagem de diretório aceita.
- Nenhum arquivo apareceu na listagem.

### Informações de segurança

O script `ftp-syst` identificou:
- Comunicação de controle sem criptografia.
- Comunicação de dados sem criptografia.
- Timeout de sessão informado de 300 segundos.

### Teste de escrita

Foi realizada uma tentativa controlada de envio de arquivo utilizando:

```text
put teste-ftp.txt
```

O servidor respondeu:

```text
553 Could not create file.
```

Isso indica que o upload foi recusado no destino testado. Não comprova que todos os diretórios do servidor impedem escrita.

### Conclusão FTP

O serviço permitiu acesso anônimo e listagem, mas recusou a tentativa de upload no destino testado.

A comunicação sem criptografia representa risco de exposição de informações transmitidas caso o tráfego possa ser capturado.

## 3. Auditoria SSH com Medusa

### Identificação do serviço

Comando:

```bash
nmap -sV -p 22 192.168.100.235
```

Resultado:

- Porta 22 aberta.
- Serviço OpenSSH 4.7p1.

### Preparação das wordlists

Foram criadas listas pequenas e fictícias para o laboratório.

`wordlists/users.txt`:

```text
msfadmin
usuario_teste
```

`wordlists/passwords.txt`:

```text
senha_incorreta_01
senha_incorreta_02
```

### Simulação controlada

Comando utilizado:

```bash
medusa -h 192.168.100.235 -U wordlists/users.txt -P wordlists/passwords.txt -M ssh -t 1 -O evidence/ssh-medusa.txt
```

Foram processadas quatro combinações de usuário e senha, com uma tentativa concorrente.

Resultado:
- Duas contas incluídas na lista.
- Duas senhas fictícias.
- Quatro combinações processadas.
- Nenhuma mensagem explícita de autenticação bem-sucedida.

A ausência de uma mensagem `SUCCESS` indica que o Medusa não reportou autenticação bem-sucedida.

### Evidências

- `evidence/ssh-medusa.txt`
- `evidence/ssh-medusa-full.txt`

O segundo arquivo contém a saída completa capturada com `tee`.

## 4. Análise dos resultados

A investigação demonstrou que:

- Serviços acessíveis não representam necessariamente autenticação vulnerável.
- O acesso anônimo ao FTP pode expor informações disponíveis no servidor.
- A ausência de criptografia permite observar dados transmitidos por alguém capaz de capturar o tráfego.
- Permissão de leitura não significa permissão de escrita.
- O Medusa permite automatizar tentativas controladas de autenticação.
- O registro de evidências é importante para reproduzir e analisar os testes.

## 5. Medidas de mitigação

### FTP

- Desabilitar autenticação anônima quando desnecessária.
- Utilizar SFTP ou FTPS para proteger a comunicação.
- Restringir permissões de leitura e escrita.
- Monitorar acessos e transferências.

### SSH

- Preferir autenticação por chave pública.
- Exigir senhas fortes e exclusivas.
- Limitar tentativas de autenticação.
- Monitorar tentativas suspeitas.
- Restringir o acesso a origens autorizadas.

### Segurança geral

- Desativar serviços desnecessários.
- Manter sistemas e serviços atualizados.
- Aplicar o princípio do menor privilégio.
- Monitorar logs e revisar configurações periodicamente.

## 6. Limitações do projeto

O laboratório concentrou os testes práticos em FTP e SSH.

Os cenários de DVWA e SMB/password spraying descritos como possibilidades no desafio não foram implementados nesta versão.

Também não foi realizada uma análise interna dos logs do Metasploitable.

Os resultados apresentados correspondem somente aos testes efetivamente executados.

## 7. Estrutura do projeto

```text
dio-password-auditing-lab/
├── README.md
├── ANOTACOES.md
├── wordlists/
├── scripts/
├── evidence/
│   ├── nmap-initial.txt
│   └── ...
└── mitigations/
```

## Considerações finais

O projeto permitiu praticar reconhecimento de serviços, investigação de autenticação, simulação controlada de tentativas de senha e documentação de evidências.

A experiência também reforçou a importância de realizar auditorias somente em ambientes autorizados e isolados.

**Projeto desenvolvido para fins educacionais como parte do desafio da DIO.**
