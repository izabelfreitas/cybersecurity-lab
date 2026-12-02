# Lab 03 – Subnetting

## Objetivo
Dividir a rede 192.168.50.0/24 em 4 sub-redes de mesmo tamanho e relacionar o resultado com o endereçamento do laboratório.

## Raciocínio
- 4 sub-redes exigem 2 bits emprestados (2² = 4): a máscara passa de /24 para /26 (255.255.255.192).
- Restam 6 bits de host: 2⁶ = 64 endereços por sub-rede.
- Endereços utilizáveis: 64 − 2 (rede e broadcast) = 62 hosts.
- Tamanho do bloco: 64. Cada rede começa 64 acima da anterior.

## Resultado
| Sub-rede | Endereço de rede | Hosts utilizáveis | Broadcast |
|---|---|---|---|
| 1 | 192.168.50.0 | .1 a .62 | 192.168.50.63 |
| 2 | 192.168.50.64 | .65 a .126 | 192.168.50.127 |
| 3 | 192.168.50.128 | .129 a .190 | 192.168.50.191 |
| 4 | 192.168.50.192 | .193 a .254 | 192.168.50.255 |

## Aplicação ao laboratório
As VMs Ubuntu (192.168.50.10) e Windows 10 (192.168.50.20) pertencem à sub-rede 1 (.1 a .62). Hoje a rede interna usa máscara /24; com /26, as duas continuariam na mesma sub-rede e se comunicariam sem roteador.

## Análise
- Se uma VM fosse movida para a sub-rede 2 (por exemplo, 192.168.50.70/26), ela estaria em outra rede e só se comunicaria com a sub-rede 1 através de um roteador ou gateway.
- Subnetting permite segmentar redes, limitando o alcance de cada grupo de máquinas, o que é base para regras de firewall e segmentação.
- O [Lab 04](lab-04-regra-de-firewall-icmp.md) usa essas sub-redes em uma regra de firewall real.
