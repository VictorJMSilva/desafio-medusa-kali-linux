## Descrição

Projeto prático utilizando Kali Linux, Medusa e Metasploitable 2 para simular ataques de força bruta em FTP, SMB e aplicações web vulneráveis, com foco em enumeração, autenticação, análise de vulnerabilidades e medidas de mitigação.



# Objetivos

* Compreender ataques de força bruta;
* Utilizar o Kali Linux para auditoria de segurança;
* Executar testes controlados com Medusa;
* Simular ataques em FTP, SMB e aplicações web;
* Documentar processos técnicos;
* Aplicar boas práticas de segurança.



# Ambiente Utilizado

## Máquina Atacante

### Kali Linux

Ferramentas utilizadas:

* Medusa
* Nmap
* Hydra
* Firefox
* SMBClient

## Máquina Vulnerável

### Metasploitable 2

Serviços explorados:

* FTP
* SMB
* DVWA

## Virtualização

Software utilizado:

* VirtualBox

Configuração de rede:

* Host-Only Adapter



# Topologia do Laboratório

|Máquina|IP|Função|
|-|-|-|
|Kali Linux|192.168.56.10|Máquina atacante|
|Metasploitable 2|192.168.56.20|Máquina vulnerável|



# Enumeração Inicial

Antes dos testes foi realizado reconhecimento utilizando o Nmap.

## Comando utilizado

nmap -sV 192.168.56.20


## Resultado esperado

Serviços identificados:

* FTP
* SMB
* HTTP
* SSH



# Ataque de Força Bruta em FTP

## Objetivo

Realizar ataque de força bruta contra o serviço FTP utilizando o Medusa.

## Wordlist utilizada

Arquivo: users.txt


admin
msfadmin
user
test
postgres
service


Arquivo: passwords.txt


123456
admin
password
root
msfadmin
123123
qwerty


## Comando utilizado


medusa -h 192.168.56.20 -U users.txt -P passwords.txt -M ftp


## Resultado

O Medusa identificou credenciais válidas:


Login: msfadmin
Password: msfadmin


## Validação do acesso


ftp 192.168.56.20


Foi possível autenticar com sucesso utilizando as credenciais encontradas.



# Ataque em Formulário Web com DVWA

## Objetivo

Simular múltiplas tentativas de autenticação em uma aplicação vulnerável.

## Acesso ao DVWA

URL utilizada:


http://192.168.56.20/dvwa


## Credenciais padrão utilizadas


admin
password


## Procedimento

1. Acessar o DVWA;
2. Configurar o nível de segurança como LOW;
3. Navegar até a página de login;
4. Realizar testes de autenticação;
5. Validar comportamento da aplicação diante de múltiplas tentativas.

## Observações

Foi possível perceber ausência de:

* bloqueio por tentativas;
* CAPTCHA;
* MFA;
* limitação de requisições.

Essas falhas facilitam ataques automatizados.



# Password Spraying em SMB

## Objetivo

Testar senhas comuns em múltiplos usuários do serviço SMB.

## Enumeração de usuários

Comando utilizado:


enum4linux 192.168.56.20


## Ataque com Medusa


medusa -h 192.168.56.20 -U users.txt -p password -M smbnt


## Resultado

Foi possível identificar usuários utilizando senhas fracas.



# Medidas de Mitigação

## FTP

* Desativar autenticação simples;
* Utilizar senhas fortes;
* Implementar bloqueio após tentativas inválidas;
* Utilizar SFTP em vez de FTP.

## Aplicações Web

* Implementar MFA;
* Utilizar CAPTCHA;
* Limitar tentativas de login;
* Monitorar logs;
* Aplicar políticas de senha forte.

## SMB

* Desabilitar SMBv1;
* Restringir acessos;
* Aplicar princípio do menor privilégio;
* Utilizar políticas de bloqueio de conta.





## Conclusão

Durante o desenvolvimento deste laboratório foi possível compreender como ataques de força bruta funcionam em diferentes serviços.

O uso do Medusa facilitou a automação dos testes e demonstrou a importância de políticas adequadas de autenticação.

Também foi possível observar como senhas fracas, ausência de MFA e falta de mecanismos de proteção aumentam significativamente o risco de comprometimento de sistemas.



# Referências

* Kali Linux Official Documentation
* Medusa Documentation
* DVWA Documentation
* Nmap Reference Guide
* OWASP Authentication Cheat Sheet
* 

