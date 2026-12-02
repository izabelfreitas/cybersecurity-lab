# Lab 01 – Topologia e endereçamento

## Objetivo
Documentar a topologia e o plano de endereçamento do laboratório.

## Ambiente
VirtualBox com duas VMs: Ubuntu (cyberLab-linux) e Windows 10.

## Procedimento
1. Ubuntu: `ip a`
2. Windows: `ipconfig /all`

## Resultado
| VM | Adaptador | Endereço | Tipo |
|---|---|---|---|
| Ubuntu | enp0s3 | 10.0.2.15/24 | NAT (DHCP) |
| Ubuntu | enp0s8 | 192.168.50.10/24 | Rede interna (estático) |
| Windows 10 | Ethernet | 10.0.2.15/24 | NAT (DHCP) |
| Windows 10 | Ethernet 2 | 192.168.50.20/24 | Rede interna (estático) |

Saída do `ip a` no Ubuntu:

![ip a no Ubuntu](imagens/ip-a-ubuntu.png)

Topologia:

```mermaid
flowchart LR
    UB["Ubuntu (cyberLab-linux)<br/>enp0s3: 10.0.2.15/24 NAT<br/>enp0s8: 192.168.50.10/24"]
    WIN["Windows 10<br/>Ethernet: 10.0.2.15/24 NAT<br/>Ethernet 2: 192.168.50.20/24"]
    INT(["Rede interna<br/>192.168.50.0/24"])
    NAT1(["NAT do VirtualBox (Ubuntu)"])
    NAT2(["NAT do VirtualBox (Windows)"])
    NET((Internet))
    UB --- INT
    WIN --- INT
    UB --- NAT1 --> NET
    WIN --- NAT2 --> NET
```

## Análise
- Máscara /24 (255.255.255.0): rede 192.168.50.0, broadcast 192.168.50.255.
- No adaptador NAT do Windows, o gateway (10.0.2.2) e o DNS (10.0.2.3) são recebidos por DHCP.
- A rede interna não tem gateway: comunica apenas as duas VMs e por isso é isolada da rede real.
- O endereço 10.0.2.15 se repete nas duas VMs porque, no NAT padrão do VirtualBox, cada VM fica em uma rede privada isolada e as VMs não se enxergam por ela.
- Por isso foi criada a rede interna 192.168.50.0/24, com IP fixo em cada VM.

## Problemas encontrados
Nenhum.
