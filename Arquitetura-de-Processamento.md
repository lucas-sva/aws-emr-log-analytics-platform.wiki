# Arquitetura de Processamento e FinOps (EMR) 🧠

O "cérebro" da plataforma é um cluster **Amazon EMR on EC2**. A arquitetura foca agressivamente em **Redução de Custos** usando Instâncias Spot.

## Estratégia de Instâncias (Master vs. Task)
| Função | Estratégia | Por quê? |
| :--- | :--- | :--- |
| **Master** | **On-Demand** | O "Gerente" não pode cair. Garante estabilidade do cluster. |
| **Core** | **On-Demand** | Garante integridade do HDFS. |
| **Task** | **Spot** (-90% custo) | Processamento puro. Se a máquina for reclamada pela AWS, o cluster apenas reprocessa a tarefa em outro nó. |

## Instance Fleets
Utilizamos **Fleets** em vez de Groups. Isso permite listar múltiplas famílias de instâncias (ex: `m5`, `r5`, `c5`). O EMR escolhe automaticamente a mais barata disponível no momento, garantindo que o cluster suba mesmo em horários de pico.