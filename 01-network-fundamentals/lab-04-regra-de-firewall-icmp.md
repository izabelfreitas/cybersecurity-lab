# Lab 04 – Restrição de origem em uma regra do Firewall do Windows

## Objetivo
Alterar o escopo de endereço remoto de uma regra de entrada do Firewall do Windows 10 para permitir ou bloquear solicitações de ping (ICMP) conforme a sub-rede de origem, validando o comportamento por meio de testes.

## Ambiente
- Windows 10 (192.168.50.20/24) e Ubuntu (192.168.50.10/24), conectados à rede interna do VirtualBox.
- Firewall local do Windows 10.
- Regra utilizada: “Compartilhamento de Arquivo e Impressora (Solicitação de Eco – ICMPv4-In)”.

## Procedimento
1. Alterar o endereço remoto permitido pela regra para `192.168.50.64/26` (segunda sub-rede calculada no Lab 03).
2. Consultar o filtro de endereço da regra com `Get-NetFirewallAddressFilter` para verificar o escopo configurado.
3. A partir do Ubuntu (origem `192.168.50.10`), executar `ping -c 4 192.168.50.20`.
4. Alterar o escopo para `192.168.50.0/26` (primeira sub-rede) e repetir o teste.
5. Ao final, restaurar o escopo original da regra (`Any`, conforme registrado durante a atividade).

> Observação: os comandos foram executados no PowerShell para modificar e consultar uma regra do Firewall do Windows. Esta atividade demonstra configuração de firewall local em uma máquina virtual; não representa administração de firewall corporativo/appliance.

## Resultado
| Etapa | Escopo configurado na regra | Resultado do ping com origem 192.168.50.10 |
|---|---|---|
| 1 | `192.168.50.64/26` (sub-rede 2) | 4 pacotes enviados, 0 recebidos; 100% de perda. |
| 2 | `192.168.50.0/26` (sub-rede 1) | 4/4 respostas; 0% de perda. |
| 3 | Após a restauração do escopo original (`Any`) | 4/4 respostas; 0% de perda. |

![Testes de ping](imagens/lab-04-ping-bloqueado-e-liberado.png)

## Análise
- A origem `192.168.50.10` pertence à sub-rede `192.168.50.0/26`. Quando a regra permitia somente a sub-rede `192.168.50.64/26`, o tráfego de ICMP dessa origem não correspondia ao escopo permitido e o ping não recebeu respostas.
- Ao alterar o escopo para `192.168.50.0/26`, a origem passou a corresponder ao intervalo permitido e o ping foi respondido.
- A restauração para `Any` retornou a regra ao escopo amplo que havia sido observado antes do teste.
- O exercício demonstra como o escopo por endereço de origem pode restringir o tráfego permitido por uma regra local. Em ambientes corporativos, alterações desse tipo precisam seguir a política de segurança, o processo de aprovação e a necessidade do serviço.
- O princípio do menor privilégio orienta a permitir somente as origens necessárias, evitando escopos mais amplos do que o requerido.
- A atividade aplica, em um cenário controlado, o cálculo de subnetting documentado no [Lab 03](lab-03-subnetting.md).

## Problemas encontrados
Nenhum problema adicional foi registrado durante os testes.
