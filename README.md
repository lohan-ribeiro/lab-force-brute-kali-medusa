# Laboratório de segurança: Medusa, Kali Linux e Metasploitable 2

## Objetivo

O objetivo deste projeto é estudar, em um laboratório controlado, como falhas de configuração e senhas frágeis podem expor serviços de autenticação. Para isso, são utilizados o Kali Linux e a ferramenta Medusa, com o Metasploitable 2 e o DVWA como ambientes vulneráveis de teste. O estudo aborda FTP, formulários de login web e SMB, além de técnicas de tentativa de credenciais e formas de prevenção.

> **Nota:** Devido às limitações de hardware do ambiente, este repositório será utilizado principalmente para documentar o aprendizado em cibersegurança.

## O que aprendi

- Como serviços mal configurados e credenciais fracas podem comprometer a segurança de um sistema.
- Como funciona a auditoria autorizada de autenticação com Medusa em um ambiente de laboratório.
- **Força bruta:** tentativa de diversas senhas para uma conta.
- **Password spraying:** tentativa de poucas senhas em várias contas.
- **Credential stuffing:** uso de combinações de credenciais previamente expostas, explorando a reutilização de senhas.
- A criação de listas de usuários e senhas exclusivamente para testes autorizados.
- A avaliação de autenticação em serviços FTP e em formulários de login web no DVWA.
- A enumeração de serviços SMB e os riscos de compartilhamentos com permissões inadequadas.
- O uso do `smbclient` para interagir com compartilhamentos SMB quando há autorização.
- A importância de manter o laboratório isolado e de aplicar medidas preventivas para reduzir tentativas de acesso indevidas.
- Os arquivos `users.txt` e `passwords.txt` são material de documentação; não devem conter credenciais reais nem ser usados contra sistemas de terceiros.

## Principais aprendizados de segurança

- Serviços expostos sem necessidade aumentam a superfície de ataque.
- Senhas fracas ou reutilizadas facilitam o comprometimento de contas.
- Compartilhamentos SMB permissivos podem expor arquivos e recursos.
- A falta de controles e monitoramento para tentativas repetidas dificulta a detecção de ataques.
- Testes devem ser realizados somente em ambientes próprios ou com autorização explícita; um laboratório vulnerável não concede autorização para testar sistemas reais.

## Cuidados e medidas de prevenção

- Faça testes somente em máquinas próprias ou com autorização explícita e escopo definido.
- Mantenha o laboratório isolado da internet e de redes de produção.
- Use senhas fortes e únicas, armazene-as em um gerenciador de senhas e habilite MFA sempre que possível.
- Aplique limitação de tentativas, atrasos progressivos e alertas para padrões de autenticação suspeitos.
- Monitore falhas de login e investigue tentativas distribuídas entre várias contas.
- Desative serviços desnecessários, mantenha sistemas atualizados e restrinja o acesso a FTP e SMB às redes e aos usuários que realmente precisam deles.
- Revise permissões de compartilhamentos, aplique menor privilégio e remova contas e credenciais de teste ao terminar.

## Aviso

Este material é educacional e voltado à defesa. Não execute testes contra sistemas, contas ou serviços de terceiros. O DVWA e o Metasploitable 2 devem permanecer em uma rede de laboratório isolada e ser usados apenas conforme suas instruções e autorização.
