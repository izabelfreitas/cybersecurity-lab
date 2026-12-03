# Lab 03 – Subnetting

## Objetivo
Dividir conceitualmente a rede 192.168.50.0/24 em 4 sub-redes de mesmo tamanho e relacionar o cálculo com o endereçamento utilizado no laboratório.

## Raciocínio
- Para obter 4 sub-redes, são emprestados 2 bits da parte de host (2² = 4): a máscara passa de /24 para /26 (255.255.255.192).
- Restam 6 bits para hosts: 2⁶ = 64 endereços por sub-rede.
- Endereços utilizáveis: 64 − 2 (endereço de rede e broadcast) = 62 hosts.
- O tamanho do bloco é 64; portanto, cada sub-rede começa 64 endereços depois da anterior.

## Resultado
| Sub-rede | Endereço de rede | Hosts utilizáveis | Broadcast |
|---|---|---|---|
| 1 | 192.168.50.0/26 | 192.168.50.1 a 192.168.50.62 | 192.168.50.63 |
| 2 | 192.168.50.64/26 | 192.168.50.65 a 192.168.50.126 | 192.168.50.127 |
| 3 | 192.168.50.128/26 | 192.168.50.129 a 192.168.50.190 | 192.168.50.191 |
| 4 | 192.168.50.192/26 | 192.168.50.193 a 192.168.50.254 | 192.168.50.255 |

## Aplicação ao laboratório
As VMs Ubuntu (192.168.50.10) e Windows 10 (192.168.50.20) pertencem à primeira sub-rede calculada (.1 a .62). A rede interna do laboratório continua configurada com máscara /24; o /26 foi utilizado nesta atividade para exercitar o cálculo e testar o conceito de escopo por sub-rede.

## Análise
- Se uma VM fosse configurada como 192.168.50.70/26, ela pertenceria à segunda sub-rede. Para se comunicar com uma máquina da primeira sub-rede, seria necessário roteamento por um gateway adequado.
- O subnetting permite dividir uma rede em segmentos menores. Essa separação pode ajudar a limitar a comunicação entre grupos de máquinas e apoiar a aplicação de controles de segurança.
- No [Lab 04](lab-04-regra-de-firewall-icmp.md), o cálculo de sub-redes foi usado para definir e testar o escopo de uma regra do Firewall do Windows. A rede do laboratório não foi reconfigurada de /24 para /26.
