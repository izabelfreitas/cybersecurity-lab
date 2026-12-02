# Lab 02 – Conectividade entre VMs

## Objetivo
Validar a comunicação entre as VMs Ubuntu e Windows 10 pela rede interna 192.168.50.0/24 e a saída para a internet pelo adaptador NAT.

## Ambiente
- VirtualBox; VM Ubuntu (192.168.50.10/24) e VM Windows 10 (192.168.50.20/24)
- Rede interna sem gateway; adaptador NAT em cada VM para a internet

## Procedimento
1. Ubuntu: `ping -c 4 192.168.50.20`
2. Windows: `ping 192.168.50.10`
3. Ubuntu: `ping -c 4 8.8.8.8` e `ping -c 4 google.com`

## Resultado
- **Ubuntu → Windows:** 4/4 respostas, 0% de perda, TTL 128.

  ![Ubuntu para Windows](imagens/ping-ubuntu-para-windows.png)

- **Windows → Ubuntu:** 4/4 respostas, 0% de perda, TTL 64.

  ![Windows para Ubuntu](imagens/ping-windows-para-ubuntu.png)

- **Ubuntu → internet:** `ping -c 4 8.8.8.8` com 4/4 respostas e 0% de perda (média ~12 ms); `ping -c 4 google.com` com 4/4 respostas (média ~64 ms), confirmando a resolução de DNS.

  ![Ubuntu para a internet](imagens/ping-ubuntu-internet-dns.png)

## Análise
- A latência abaixo de 1 ms e o TTL sem decremento indicam comunicação direta no mesmo segmento, sem roteador.
- TTL 128 e 64 correspondem aos valores iniciais padrão de Windows e Linux.
- As VMs se enxergam pela rede interna porque, no NAT padrão do VirtualBox, cada VM fica em uma rede privada isolada.
- Firewall do Windows: ligado nos perfis Domínio, Privado e Público. O ping do Ubuntu é permitido pela regra de entrada "Compartilhamento de Arquivo e Impressora (Solicitação de Eco – ICMPv4-In)", habilitada para os perfis Privado e Público. Para o perfil Domínio, a mesma regra está desabilitada.
- Observação de segurança: a regra libera ICMP de entrada para qualquer origem nos perfis Privado e Público. Em laboratório isso é aceitável, mas em um ambiente real o ideal seria restringir a origem à rede interna (192.168.50.0/24). Esse ajuste é testado no [Lab 04](lab-04-regra-de-firewall-icmp.md).

## Problemas encontrados
- `ping -c google.com` retornou "invalid argument": a opção `-c` exige o número de pacotes (ex.: `-c 4`). Corrigido ao informar o número.
- Observação a investigar: respostas de internet com TTL 255 no NAT do VirtualBox.
