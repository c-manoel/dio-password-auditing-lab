# Diário de Aprendizagem - Auditoria de Senhas

Projeto desenvolvido durante o desafio da DIO, utilizando Kali Linux, Metasploitable 2, Nmap e Medusa.

Este documento registra as etapas executadas, os resultados observados e os aprendizados adquiridos durante a construção do laboratório.

Todos os testes foram realizados em ambiente virtual isolado e controlado.

---

## 1. Preparação do laboratório

### Ambiente utilizado

| Componente | Configuração |
|---|---|
| Sistema de auditoria | Kali Linux |
| Sistema alvo | Metasploitable 2 |
| Virtualizador | QEMU/KVM |
| Rede virtual | lab-dio |
| IP Kali | 192.168.100.251 |
| IP Metasploitable | 192.168.100.235 |

Foi criada uma rede virtual isolada para permitir a comunicação entre as máquinas sem expor o laboratório à rede externa.

A comunicação entre Kali e Metasploitable foi validada por meio de testes de conectividade.

### Aprendizado

A separação do ambiente de testes é importante para evitar que atividades de auditoria afetem sistemas que não fazem parte do laboratório.

---

## 2. Reconhecimento com Nmap

### 2.1 Descoberta de hosts

Comando utilizado:

```bash
nmap -sn 192.168.100.0/24
```

### Resultado

Foram identificados três hosts ativos:

- Gateway virtual.
- Kali Linux: 192.168.100.251.
- Metasploitable 2: 192.168.100.235.

### Aprendizado

A opção `-sn` realiza descoberta de hosts sem executar uma varredura convencional de portas.

Essa etapa permite identificar quais dispositivos estão ativos na rede antes de investigar seus serviços.

### 2.2 Identificação de serviços

Comando utilizado:

```bash
nmap -sV 192.168.100.235
```

### Resultado

Foram identificadas:

- 23 portas TCP abertas.
- 977 portas TCP fechadas.

Entre os serviços encontrados estavam:

- FTP.
- SSH.
- Telnet.
- HTTP.
- SMB.
- MySQL.
- PostgreSQL.
- Outros serviços de rede.

Dois serviços FTP chamaram a atenção:

| Porta | Serviço identificado |
|---|---|
| 21 | vsftpd 2.3.4 |
| 2121 | ProFTPD 1.3.1 |

Também foram identificados SSH na porta 22 e SMB nas portas 139 e 445.

### Aprendizado

A opção `-sV` tenta identificar versões dos serviços em execução.

A identificação de uma porta aberta ou de uma versão antiga não comprova, por si só, que exista uma vulnerabilidade explorável. É necessário investigar o comportamento e a configuração do serviço.

**Evidência:** `evidence/nmap-initial.txt`

---

## 3. Auditoria do FTP

### 3.1 Identificação do serviço

Comando:

```bash
nmap -sV -p 21 192.168.100.235
```

### Resultado

```text
21/tcp open ftp vsftpd 2.3.4
```

Foi identificado o serviço vsftpd 2.3.4 na porta 21.

### 3.2 Verificação de autenticação anônima

Comando:

```bash
nmap -p 21 --script ftp-anon 192.168.100.235
```

### Resultado

```text
21/tcp open ftp
|_ftp-anon: Anonymous FTP login allowed (FTP code 230)
```

O servidor permitiu autenticação utilizando o usuário anônimo.

O código FTP 230 indica que o login foi realizado com sucesso.

**Evidência:** `evidence/ftp/ftp-anon-check.txt`

### 3.3 Teste manual de acesso

Foi realizada uma conexão utilizando o cliente FTP:

```bash
ftp 192.168.100.235
```

Credencial utilizada:

```text
Usuário: anonymous
Senha: Enter
```

Após a autenticação, foi executado:

```text
ls
```

### Resultado

- Conexão estabelecida.
- Login anônimo aceito.
- Listagem de diretório permitida.
- Nenhum arquivo apareceu na listagem.

A ausência de arquivos na saída não permite afirmar definitivamente que o diretório esteja vazio. Apenas indica que nenhum arquivo foi apresentado naquela consulta.

### 3.4 Informações do servidor

Comando:

```bash
nmap -p 21 --script ftp-syst 192.168.100.235
```

### Descobertas

- Servidor identificado como vsFTPd 2.3.4.
- Sessão identificada pelo servidor como usuário `ftp`.
- Timeout informado de 300 segundos.
- Conexão de controle sem criptografia.
- Conexão de dados sem criptografia.

### Aprendizado

O FTP tradicional transmite informações sem criptografia.

Isso representa um risco porque alguém com capacidade de capturar o tráfego da rede pode observar dados transmitidos durante a comunicação.

Também foi possível compreender a diferença entre autenticação anônima e comunicação criptografada: são características distintas do serviço.

### 3.5 Teste de escrita

Foi criado um arquivo de teste no Kali:

```bash
echo "Teste de auditoria FTP" > teste-ftp.txt
```

Em seguida, foi realizada uma tentativa de envio pelo cliente FTP:

```text
put teste-ftp.txt
```

### Resultado

```text
553 Could not create file.
```

O servidor recusou a criação do arquivo no destino testado.

Isso demonstra que o upload não foi permitido naquela tentativa específica. Não comprova que todos os diretórios do servidor possuam a mesma restrição.

**Evidência:** `evidence/ftp/ftp-write-test.txt`

### 3.6 Estado da auditoria FTP

| Verificação | Resultado |
|---|---|
| Serviço FTP acessível | Sim |
| Login anônimo | Permitido |
| Listagem de diretório | Permitida |
| Arquivos apresentados | Nenhum |
| Comunicação criptografada | Não |
| Tentativa de upload | Recusada (553) no destino testado |

### Conclusão FTP

O serviço FTP permitiu acesso anônimo e listagem de diretório, mas recusou a tentativa de envio de arquivo no destino testado.

A comunicação sem criptografia representa um risco de exposição de informações transmitidas.

---

## 4. Auditoria SSH com Medusa

### 4.1 Identificação do serviço SSH

Comando:

```bash
nmap -sV -p 22 192.168.100.235
```

### Resultado

```text
22/tcp open ssh OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
```

Foi identificado um serviço SSH utilizando OpenSSH 4.7p1.

A identificação da versão não comprova, isoladamente, uma falha de autenticação.

### 4.2 Conhecendo o Medusa

Foi consultada a ajuda do Medusa para compreender sua sintaxe e seus parâmetros.

Comando:

```bash
medusa -h
```

A ferramenta apresentou a sintaxe de utilização e os parâmetros disponíveis.

Também foram consultados os módulos:

```bash
medusa -d
```

Foi confirmado que o módulo SSH estava disponível:

```text
ssh.mod : Brute force module for SSH v2 sessions
```

Para consultar as opções específicas do módulo:

```bash
medusa -M ssh -q
```

### Aprendizado

O Medusa permite automatizar testes de autenticação em diferentes serviços por meio de módulos específicos.

O parâmetro `-M` seleciona o módulo utilizado.

No laboratório, foi escolhido o módulo SSH.

### 4.3 Preparação das wordlists

Foram criados dois arquivos com valores fictícios para a simulação.

Arquivo `wordlists/users.txt`:

```text
msfadmin
usuario_teste
```

Arquivo `wordlists/passwords.txt`:

```text
senha_incorreta_01
senha_incorreta_02
```

As listas possuem:

- Dois nomes de usuário.
- Duas senhas fictícias.
- Quatro combinações possíveis.

### Aprendizado

Wordlists são arquivos utilizados para fornecer possíveis nomes de usuários e senhas às ferramentas de auditoria.

A utilização de listas pequenas permitiu compreender o funcionamento da ferramenta sem realizar um volume elevado de tentativas.

### 4.4 Execução da simulação

Comando utilizado:

```bash
medusa -h 192.168.100.235 -U wordlists/users.txt -P wordlists/passwords.txt -M ssh -t 1 -O evidence/ssh-medusa.txt
```

### Significado dos parâmetros

| Parâmetro | Função |
|---|---|
| `-h` | Define o host alvo |
| `-U` | Informa o arquivo de usuários |
| `-P` | Informa o arquivo de senhas |
| `-M` | Seleciona o módulo SSH |
| `-t 1` | Define uma tentativa concorrente |
| `-O` | Define o arquivo de saída do Medusa |

### Resultado

Foram processadas quatro combinações:

| Usuário | Senha |
|---|---|
| msfadmin | senha_incorreta_01 |
| msfadmin | senha_incorreta_02 |
| usuario_teste | senha_incorreta_01 |
| usuario_teste | senha_incorreta_02 |

Não foi apresentada nenhuma mensagem explícita de autenticação bem-sucedida.

O resultado `ACCOUNT CHECK` indica que uma combinação estava sendo verificada. Não significa que o login foi aceito.

### 4.5 Captura da saída completa

O primeiro arquivo gerado pelo parâmetro `-O` não apresentou todas as linhas detalhadas da execução.

Para preservar a saída completa, foi utilizado:

```bash
medusa -h 192.168.100.235 -U wordlists/users.txt -P wordlists/passwords.txt -M ssh -t 1 2>&1 | tee evidence/ssh-medusa-full.txt
```

O comando `tee` permitiu visualizar a saída no terminal e salvá-la simultaneamente em um arquivo.

**Evidências:**

- `evidence/ssh-medusa.txt`
- `evidence/ssh-medusa-full.txt`

### 4.6 Conclusão SSH

A simulação demonstrou como o Medusa utiliza listas de usuários e senhas para automatizar verificações de autenticação.

As quatro combinações foram processadas e nenhuma autenticação bem-sucedida foi reportada pela ferramenta.

Não foi realizado teste com uma senha válida, nem análise dos logs internos do servidor.

---

## 5. Análise geral dos resultados

Durante a auditoria, foram observados diferentes aspectos relacionados à segurança dos serviços.

### FTP

- O serviço permitia autenticação anônima.
- A listagem de diretório foi aceita.
- A comunicação não utilizava criptografia.
- A tentativa de upload foi recusada no destino testado.

### SSH

- O serviço estava acessível na porta 22.
- O Medusa conseguiu processar as combinações fornecidas.
- Nenhuma autenticação bem-sucedida foi reportada.

### Principais aprendizados

1. Reconhecer um serviço não significa comprovar uma vulnerabilidade.
2. Uma autenticação permitida pode representar exposição de informações.
3. Acesso de leitura não significa necessariamente permissão de escrita.
4. Serviços sem criptografia podem expor informações transmitidas.
5. Ferramentas como Medusa automatizam verificações de autenticação.
6. Wordlists influenciam diretamente as combinações testadas.
7. Evidências são fundamentais para documentar e reproduzir uma auditoria.

---

## 6. Recomendações de mitigação

As seguintes medidas foram identificadas como recomendações de segurança.

### FTP

- Desabilitar autenticação anônima quando não for necessária.
- Utilizar SFTP ou FTPS para proteger a comunicação.
- Restringir permissões de leitura e escrita.
- Monitorar acessos e transferências.

### SSH

- Preferir autenticação por chave pública.
- Exigir senhas fortes e exclusivas.
- Limitar tentativas de autenticação.
- Monitorar tentativas de login suspeitas.
- Restringir o acesso SSH a origens autorizadas.

### Segurança geral

- Desativar serviços desnecessários.
- Manter sistemas e serviços atualizados.
- Aplicar o princípio do menor privilégio.
- Monitorar logs.
- Revisar configurações periodicamente.

### Observação

As medidas apresentadas são recomendações. Elas não foram aplicadas nem validadas no sistema alvo durante esta auditoria.

---

## 7. Limitações do laboratório

O projeto concentrou os testes práticos em FTP e SSH.

Os cenários de DVWA e SMB/password spraying descritos como possibilidades no desafio não foram implementados nesta versão.

Também não foram realizados:

- Testes de força bruta com Medusa no FTP.
- Automação de autenticação em formulário web com DVWA.
- Password spraying em SMB.
- Análise interna dos logs do Metasploitable.

Essas limitações foram registradas para manter a documentação fiel às atividades efetivamente executadas.

---

## 8. Considerações finais

A realização deste laboratório permitiu compreender melhor o processo de reconhecimento de serviços, investigação de mecanismos de autenticação e utilização de ferramentas de auditoria.

Além da prática com Nmap e Medusa, o projeto reforçou a importância de interpretar corretamente os resultados, registrar evidências e propor medidas de mitigação.

A experiência também demonstrou que uma auditoria não consiste apenas em executar ferramentas, mas em compreender o comportamento dos serviços e avaliar os riscos encontrados.

**Projeto desenvolvido para fins educacionais como parte do desafio da DIO.**
