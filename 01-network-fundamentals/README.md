# 🌐 Network Fundamentals

## Objetivo

Documentar meus estudos sobre os fundamentos de redes de computadores, desenvolvendo conhecimentos essenciais para a área de Cibersegurança.

## Conteúdos em estudo

- Fundamentos de redes de computadores
- Modelo OSI e TCP/IP
- Endereçamento IPv4
- Máscaras de sub-rede e subnetting
- Gateway padrão
- DNS e DHCP
- Protocolos e portas de comunicação

## Ferramentas

- Cisco Networking Academy
- Cisco Packet Tracer

## Atividades

As atividades e os exercícios serão documentados conforme forem estudados e realizados, incluindo explicações técnicas, simulações e resultados obtidos.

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

## Status

🚧 Em andamento
