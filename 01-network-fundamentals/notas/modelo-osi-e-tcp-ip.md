# Modelo OSI e TCP/IP

O modelo OSI é um modelo de comunicação dividido em 7 camadas, cada uma responsável por uma parte do processo de comunicação entre dispositivos.

| Camada | Função resumida | Exemplo | Exemplo de risco |
|---|---|---|---|
| 7 – Aplicação | Serviços usados pelo usuário | HTTP, DNS | SQL injection, phishing |
| 6 – Apresentação | Formato e criptografia | TLS | Configurações fracas de criptografia |
| 5 – Sessão | Controle do diálogo entre sistemas | Sessões de login | Sequestro de sessão |
| 4 – Transporte | Entrega fim a fim, portas | TCP, UDP | SYN flood, varredura de portas |
| 3 – Rede | Endereçamento e roteamento | IP, ICMP | IP spoofing, ping sweep |
| 2 – Enlace de dados | Comunicação no mesmo segmento | MAC, switch | ARP spoofing |
| 1 – Física | Meio físico | Cabos, Wi-Fi | Acesso físico, interceptação |

## Por que importa em segurança
Cada camada pode representar vulnerabilidades, ataques ou falhas de segurança. Saber em qual camada o problema ocorre ajuda a escolher o controle adequado e a investigar. Exemplo do laboratório: a regra de firewall do [Lab 04](../lab-04-regra-de-firewall-icmp.md) atua na camada 3 (ICMP e endereços IP).

## Relação com o TCP/IP
O modelo TCP/IP agrupa as camadas em 4: Acesso à rede (1 e 2), Internet (3), Transporte (4) e Aplicação (5 a 7).
