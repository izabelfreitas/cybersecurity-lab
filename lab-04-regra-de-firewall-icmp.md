# Lab 04 – Restringindo a regra de ICMP no firewall do Windows

## Objetivo
Controlar a origem permitida para ping (ICMP) no Windows 10 usando o escopo da regra de firewall e validar o resultado com testes.

## Ambiente
- Windows 10 (192.168.50.20/24) e Ubuntu (192.168.50.10/24), rede interna
- Regra: "Compartilhamento de Arquivo e Impressora (Solicitação de Eco – ICMPv4-In)"

## Procedimento
1. Restringir o endereço remoto da regra a 192.168.50.64/26 (sub-rede 2) com `Set-NetFirewallRule -RemoteAddress`.
2. Conferir o escopo com `Get-NetFirewallAddressFilter`.
3. Testar do Ubuntu: `ping -c 4 192.168.50.20`.
4. Alterar o escopo para 192.168.50.0/26 (sub-rede 1) e testar de novo.
5. Ao final, a regra voltou ao escopo original ("Any"), restaurando a configuração padrão do laboratório.

## Resultado
| Escopo da regra | Resultado do ping (origem 192.168.50.10) |
|---|---|
| 192.168.50.64/26 | 100% de perda (pacotes descartados) |
| 192.168.50.0/26 | 4/4 respostas, 0% de perda, TTL 128 |

![Testes de ping](imagens/lab-04-ping-bloqueado-e-liberado.png)

## Análise
- A origem 192.168.50.10 pertence à sub-rede 1; quando a regra permitia apenas a sub-rede 2, o pacote foi descartado sem mensagem de erro.
- A regra atua na camada 3 (rede): filtra por protocolo (ICMP) e endereço de origem.
- Restringir o escopo reduz a superfície de exposição: só os endereços necessários conseguem fazer ping na máquina.
- Em ambiente de produção, a regra permaneceria restrita à rede necessária (princípio do menor privilégio).
- Aplicação prática do subnetting do [Lab 03](lab-03-subnetting.md) em uma regra de firewall real.

## Problemas encontrados
Nenhum.
