# 🔐 Cybersecurity Lab

Laboratório pessoal de estudos em Cibersegurança, criado para consolidar conhecimentos em redes, sistemas operacionais e segurança da informação por meio de estudos, simulações e atividades práticas em ambientes controlados.

O repositório documenta minha evolução técnica, desde os fundamentos de infraestrutura até conceitos e exercícios práticos de segurança cibernética em ambientes controlados.

## 🎯 Objetivo
Desenvolver uma base sólida em Cibersegurança, relacionando conceitos teóricos com exercícios práticos, documentando aprendizados, ferramentas utilizadas e resultados obtidos.

## 🖥️ Ambiente do laboratório
- **Virtualização:** Oracle VirtualBox
- **VM Linux:** Ubuntu (cyberLab-linux)
- **VM Windows:** Windows 10
- **Redes:** adaptador NAT (saída para a internet) e rede interna 192.168.50.0/24 (comunicação entre as VMs)
- **Simulação:** Cisco Packet Tracer (atividades do curso Cisco)

| VM | Adaptador | Endereço | Tipo |
|---|---|---|---|
| Ubuntu | enp0s3 | 10.0.2.15/24 | NAT (DHCP) |
| Ubuntu | enp0s8 | 192.168.50.10/24 | Rede interna |
| Windows 10 | Ethernet | 10.0.2.15/24 | NAT (DHCP) |
| Windows 10 | Ethernet 2 | 192.168.50.20/24 | Rede interna |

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

## 🧪 Trilha de estudos

### 01 — Network Fundamentals
**Status:** Em andamento

Estudo dos fundamentos de redes de computadores, com foco em:
- Modelo OSI e arquitetura TCP/IP
- Endereçamento IPv4
- Máscaras de sub-rede e subnetting
- Gateway padrão
- DNS e DHCP
- Protocolos e portas de comunicação
- Fundamentos de infraestrutura de redes

Formação: Cisco Networking Academy · Simulação: Cisco Packet Tracer

**Documentação:** [índice da etapa](01-network-fundamentals/README.md)
- [Lab 01 – Topologia e endereçamento](01-network-fundamentals/lab-01-topologia-e-enderecamento.md)
- [Lab 02 – Conectividade entre VMs](01-network-fundamentals/lab-02-conectividade-entre-vms.md)
- [Lab 03 – Subnetting](01-network-fundamentals/lab-03-subnetting.md)
- [Lab 04 – Regra de firewall para ICMP](01-network-fundamentals/lab-04-regra-de-firewall-icmp.md)
- [Notas: Modelo OSI e TCP/IP](01-network-fundamentals/notas/modelo-osi-e-tcp-ip.md)

### 02 — Linux Fundamentals
**Status:** Em desenvolvimento

Fundamentos do Linux em ambiente Ubuntu virtualizado: estrutura de diretórios, navegação pelo terminal, comandos básicos, usuários e permissões, processos e serviços, fundamentos de administração do sistema.

### 03 — Network Traffic Analysis
**Status:** Planejado

### 04 — Vulnerability Analysis
**Status:** Planejado

### 05 — Blue Team Fundamentals
**Status:** Planejado

## 📌 Metodologia
Cada atividade é documentada com: objetivo, ambiente, procedimento, resultado, análise e problemas encontrados.

## 🔒 Ambiente e responsabilidade
As atividades práticas de segurança são realizadas exclusivamente em ambientes próprios, simulados ou autorizados, com finalidade educacional.

### Escopo das atividades práticas
Os exercícios são realizados em ambiente próprio e virtualizado. A atividade de firewall documentada nesta etapa utiliza o Firewall do Windows 10 da máquina virtual; não representa experiência profissional com administração de firewalls corporativos ou appliances.

Este repositório representa uma jornada de aprendizado contínuo em Cibersegurança.
