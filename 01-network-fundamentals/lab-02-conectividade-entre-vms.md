# Lab 02 – Conectividade entre VMs

## Objetivo
Validar a comunicação entre as VMs Ubuntu e Windows 10 pela rede interna 192.168.50.0/24 e testar a saída para a internet pelo adaptador NAT.

## Ambiente
- VirtualBox; VM Ubuntu (192.168.50.10/24) e VM Windows 10 (192.168.50.20/24).
- Rede interna sem gateway; adaptador NAT independente em cada VM para acesso à internet.

## Procedimento
1. No Ubuntu: `ping -c 4 192.168.50.20`.
2. No Windows: `ping 192.168.50.10`.
3. No Ubuntu: `ping -c 4 8.8.8.8` e `ping -c 4 google.com`.

## Resultado
- **Ubuntu → Windows:** 4/4 respostas, 0% de perda, TTL 128.

  ![Ubuntu para Windows](imagens/ping-ubuntu-para-windows.png)

- **Windows → Ubuntu:** 4/4 respostas, 0% de perda, TTL 64.

  ![Windows para Ubuntu](imagens/ping-windows-para-ubuntu.png)

- **Ubuntu → internet:** `ping -c 4 8.8.8.8` com 4/4 respostas e 0% de perda (média aproximada de 12 ms); `ping -c 4 google.com` com 4/4 respostas (média aproximada de 64 ms), indicando que a resolução DNS também funcionou.

  ![Ubuntu para a internet](imagens/ping-ubuntu-internet-dns.png)

## Análise
- As duas VMs possuem endereços da mesma rede interna (192.168.50.0/24). Os testes bidirecionais, com latência inferior a 1 ms, são compatíveis com comunicação direta nesse segmento.
- Os valores TTL observados (128 nas respostas do Windows e 64 nas respostas do Ubuntu) são compatíveis com valores iniciais comumente usados por esses sistemas. O TTL, isoladamente, não comprova a ausência de roteamento; a interpretação considera também a topologia configurada e os endereços utilizados.
- As VMs se comunicam pela rede interna porque cada adaptador NAT padrão do VirtualBox funciona em uma rede privada independente. A comunicação entre elas ocorre pela interface conectada à rede interna 192.168.50.0/24.
- O Firewall do Windows estava habilitado nos perfis Domínio, Privado e Público. O ping de entrada foi permitido pela regra “Compartilhamento de Arquivo e Impressora (Solicitação de Eco – ICMPv4-In)”, habilitada nos perfis Privado e Público. No perfil Domínio, essa regra estava desabilitada.
- No estado inicial observado, a regra permitia ICMP de entrada de qualquer origem nos perfis em que estava habilitada. No laboratório, o escopo foi alterado para testar a restrição por endereço de origem. Em um ambiente corporativo, a regra deve ser definida conforme a necessidade, com escopo mínimo e validação das políticas aplicáveis.

## Problemas encontrados
- O comando `ping -c google.com` retornou “invalid argument” porque a opção `-c` no Linux exige a quantidade de pacotes. O teste foi corrigido com `ping -c 4 google.com`.
- Foi observada resposta de internet com TTL 255 durante os testes via NAT do VirtualBox. Esse comportamento foi registrado, mas não foi investigado a fundo nesta atividade.
